<p style="margin: 0.0px 0.0px 16.0px 0.0px; font: 16.0px 'Iowan Old Style'; color: #000000">The Flax runtime and compiler have the following system requirements and should be compatible with most relatively modern macOS and Linux systems.</p>
<p style="margin: 0.0px 0.0px 16.0px 0.0px; font: 16.0px 'Iowan Old Style'; color: #000000"><b>Recommended System Requirements</b></p>

Operating System | Operating System Version | Hardware Specifications | Release Status
-- | -- | -- | :--:
MacOS | Current macOS release or the previous major release. | Apple silicon processor or x86_64 processor for Intel Macs.  2-4GB of available memory. | Available
Linux | Current 64-bit distribution with current system libraries. | Commonly an x86_64 or ARM64. 2-4GB of available memory. | Available


The only additional requirement is a terminal emulator capable of interpreting ANSI escape sequences, including colour codes; thankfully, macOS's and Linux's default terminal has native support for all without any modifications.

Previous versions of Flax have been macOS only, though moving forward, with Beta 1.7 and later we'll be adding 64-bit Linux support for both amd64 and arm64 processors.  

Windows support is not being considered at this time as Flax requires a terminal capable of interpreting UNIX-style commands, which by default Windows lacks.  It might be possible to utilise the Windows Subsystem for Linux to run Flax, though this is something we haven't tested.

_The default macOS terminal using ZSH as the shell works fully without any modification whatsoever.  The default terminal setting of xterm-256colour is ideal and is the recommended configuration._

_Adjusting the line spacing of your chosen font allows for the creation of seamless images using the terminal and UTF systems._