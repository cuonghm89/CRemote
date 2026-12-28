# Third-party software

CRemote statically includes compression and decompression portions of
[Zstandard 1.5.7](https://github.com/facebook/zstd/tree/v1.5.7), copyright Meta
Platforms, Inc. and affiliates, under its BSD license. The source's alternative
GPLv2 license is also preserved. Original notices are in
`ThirdParty/zstd/LICENSE` and `ThirdParty/zstd/COPYING`, and the packaging script
copies both into `CRemote.app/Contents/Resources/Licenses/Zstandard/`.

Upstream source files are unmodified. `ThirdParty/zstd/provenance.json` records
the exact release, acquisition URL, archive digest and selected files. The local
module entry point is `ThirdParty/zstd/include/CZstd.h`. The build includes
compression, decompression and legacy formats 4–7 and disables architecture-specific assembly.

REA and Ghidra are analysis tools and are not distributed inside the Mac app.

Computer audio decoding includes the WebRTC G.722 decoder from revision
`4fdd50a57b79826ea87cc5170be78b6444d9cdf9`. Its original public-domain notice
and WebRTC BSD license are preserved in `ThirdParty/g722/LICENSE` and
`ThirdParty/g722/WEBRTC_LICENSE`, and copied into the app’s `Licenses/G722/`
folder. `ThirdParty/g722/provenance.json` records the upstream source URLs and
digests. `CRemoteG722.c` is the local allocation-checked wrapper.

Screen atlas JPEG decoding uses [stb_image](https://github.com/nothings/stb)
v2.34 by Sean Barrett, under its public-domain / MIT dual license, compiled with
only the JPEG decoder enabled. The header is unmodified; its license is kept in
`ThirdParty/stb/LICENSE` and copied into the app’s `Licenses/stb_image/` folder.
`ThirdParty/stb/provenance.json` records the source URL and digest.
`CRemoteSTB.c` is the local wrapper that converts the output to BGRA.

The supplied Windows UltraViewer executable and library files remain separate
analysis inputs and are not bundled into the native application.

The application includes the supplied `UltraViewer/8bit.dat` Zstandard decoding
dictionary as data at `Contents/Resources/8bit.dat`. It is 112,640 bytes with
SHA-256 `9aa45789d9ff9d329a623a685d57b67e33c777019de9ce1f273f21860e4bfe6b`
and dictionary ID `0x3da0bd10`. This is an UltraViewer-supplied asset, not an
independently authored or open-source dictionary. No redistribution license for
that asset was established; the supplied asset is retained for this local
interoperability build. No Windows executable code is embedded.

Updates on the Mac use [Sparkle](https://github.com/sparkle-project/Sparkle), under its MIT
license, copied into the app’s `Licenses/Sparkle/` folder.

The Windows app makes pictures for a phone's browser with
[jpeg-encoder](https://github.com/vstroebel/jpeg-encoder), under its MIT license. This
software is based in part on the work of the Independent JPEG Group.

It also makes them with [webp](https://github.com/jaredforth/webp), under its MIT license, and
[libwebp](https://chromium.googlesource.com/webm/libwebp), under this license:

```
Copyright (c) 2010, Google Inc. All rights reserved.

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions are
met:

  * Redistributions of source code must retain the above copyright
    notice, this list of conditions and the following disclaimer.

  * Redistributions in binary form must reproduce the above copyright
    notice, this list of conditions and the following disclaimer in
    the documentation and/or other materials provided with the
    distribution.

  * Neither the name of Google nor the names of its contributors may
    be used to endorse or promote products derived from this software
    without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS
"AS IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT
LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR
A PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT
HOLDER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL,
SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT
LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE,
DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY
THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT
(INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE
OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
```
