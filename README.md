# Local-first browser media notes

These are engineering notes from building [Pixlane Media](https://pixlane.media/), a browser based toolkit for images, PDFs, documents and OCR, converters, video and on device AI. I am the person building it, based in Istanbul, and this repository is where I write down the parts of the local-first approach that were harder than expected. It started as a hobby project to learn C++ and WebAssembly and grew into the tools I kept needing for my own work.

The one design rule behind all of it: for supported media workflows, the selected file is processed on the device in the browser rather than uploaded to a server. Site analytics and assistant features are separate from that local processing. Core media tools need no sign up and add no watermark.

Below are the notes.

## Uploading is the easy architecture, and that is the problem

The simplest way to build an online image or PDF tool is to upload the file, process it on a server, and return the result. Predictable hardware, mature libraries, one place to watch logs. It is the right call for plenty of products.

It also means the file leaves the device. For a holiday photo nobody cares. For an invoice, an ID scan, a contract or an internal screenshot, plenty of people care. Local-first is not a marketing word here, it is the constraint that everything else has to bend around.

## The WebAssembly boundary is where the bugs live

Most image and computer-vision work goes through a SIMD WebAssembly runtime. The compute was never the hard part. The boundary was.

The flow is boring: decode to a pixel buffer, allocate a region in the WASM heap, copy in, run, copy the result into a JS owned buffer, free the region. The bug that cost real time was returning a view straight into the heap. The next operation grows or reallocates that heap and the view silently rots. It never shows up in a single-shot test. It shows up only when someone runs three operations in a row and the output is subtly wrong.

Two rules fixed it. Copy results out before the runtime is reused. Free in a finally block, not on the happy path.

The second trap was shared state. If the runtime holds one active frame or model handle, then buttons being clickable in parallel does not mean the engine can run in parallel. The UI stays async, the engine calls get serialized behind a queue. Treating every action as an independent promise is a reliable way to corrupt output.

## Compressed size lies about memory

A few megabyte JPEG is not a few megabytes once decoded. It needs four bytes per pixel. A twenty megapixel photo is tens of megabytes before you count intermediate buffers, masks, model tensors and the output canvas.

So dimensions get inspected before the expensive decode, and mobile and desktop run under different limits. When an input is too large, building a bounded working copy beats attempting full resolution and crashing halfway. The part that matters for trust is telling the user when that happened. Silent downscaling is how you lose people.

## Removing the upload adds a download

Server-side AI hides model distribution. On-device AI exposes it. That is not automatically worse, a reusable model downloaded once can beat uploading every private file. But "your image is not uploaded" and "the page never downloads anything" are different claims, and the interface has to keep them apart.

The pattern that worked is lazy loading with separate visible states for downloading, initializing and running inference. A plain image or PDF tool should not pay the startup cost of an AI feature nobody triggered.

## What I am still unsure about

The processing is no longer the interesting problem. Discovery is. Once a toolkit spans images, video, PDF, documents, converters, dev utilities and AI, people arrive with an intent, not a desire to browse a grid. Whether categories or search is the right first move is still open.

If you want to poke at the live thing it is at https://pixlane.media/ and the feedback I actually want is blunt: is it clear on the first screen that files stay on the device for supported workflows, and does the range of tools make the right one harder to find.

## License

These notes are shared for reference. The Pixlane Media product itself is free to use but not open source.
