# ðŸŽµ RustTune

A minimal yet feature-rich audio player built with Rust + egui + rodio

![RustTune Interface](https://img.shields.io/badge/Rust-Audio%20Player-orange?style=for-the-badge&logo=rust)
![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)
![Build Status](https://img.shields.io/badge/Build-Passing-green?style=for-the-badge)

## ðŸ“· Screenshots

![RustTune Interface](screenshots/img.png)

*RustTune in action - showing the clean dark UI with centered control buttons, volume slider, and progress tracking*

## âœ¨ Features

- **ðŸŽ¶ Audio Playback** - Supports MP3 and WAV files
- **â¯ï¸ Play/Pause Control** - Start and stop playback with ease
- **ðŸ”„ Replay Function** - Restart songs from the beginning
- **ðŸ—‘ï¸ Reset Option** - Clear current song and start fresh
- **ðŸ”Š Volume Control** - Adjustable volume slider (0-100%)
- **ðŸ“Š Progress Tracking** - Real-time progress display with mm:ss format
- **ðŸŽ¯ Seeking** - Click and drag progress bar for instant seeking
- **ðŸ• Accurate Timing** - Songs stop exactly at their duration
- **ðŸŽ¨ Clean Dark UI** - Modern, centered interface design

## ðŸš€ Quick Start

### Prerequisites

- Rust 1.70+ installed
- Linux with ALSA support (for audio output)

### Installation

1. Clone the repository:
```bash
git clone <your-repo-url>
cd rusttune
```

2. Build and run:
```bash
cargo run
```

### Usage

1. **Load Audio**: Click "ðŸ“‚ Load Audio File" and select an MP3 or WAV file
2. **Play/Pause**: Use the "â–¶ï¸ Play" / "â¸ Pause" button to control playback  
3. **Replay**: Click "ðŸ”„ Replay" to restart the current song from the beginning
4. **Reset**: Click "ðŸ—‘ï¸ Reset" to clear the current song and return to file selection
5. **Volume**: Adjust the volume slider to your preferred level
6. **Seek**: Drag the progress bar to jump to any position in the song

## ðŸ› ï¸ Technical Details

### Built With

- **[Rust](https://www.rust-lang.org/)** - Systems programming language
- **[egui](https://github.com/emilk/egui)** - Immediate mode GUI framework
- **[rodio](https://github.com/RustAudio/rodio)** - Pure Rust audio playback library
- **[rfd](https://github.com/PolyMeilex/rfd)** - Native file dialog

### Architecture

- **Modular Design** - Separate `main.rs` and `player.rs` files
- **State Management** - Clean state handling with proper audio stream lifecycle
- **Error Handling** - Robust error handling for file operations and audio playback
- **Memory Safety** - Leverages Rust's ownership system for safe audio processing

### Key Improvements

âœ… **Fixed Progress Bar Issues** - Accurate timing without overflow  
âœ… **Instant Seeking** - Responsive progress bar dragging  
âœ… **Proper Song Endings** - Songs stop exactly at their duration  
âœ… **Centered UI Layout** - Professional button alignment  
âœ… **Clean Code** - Optimized comments and removed compiler warnings  
âœ… **Fast Audio Loading** - Efficient file handling and stream management  

## ðŸ“ Project Structure

```
rusttune/
â”œâ”€â”€ src/
â”‚   â”œâ”€â”€ main.rs      # Application entry point
â”‚   â””â”€â”€ player.rs    # Audio player implementation
â”œâ”€â”€ Cargo.toml       # Project dependencies
â”œâ”€â”€ Cargo.lock       # Dependency lock file
â””â”€â”€ README.md        # Project documentation
```

## ðŸ”§ Development

### Building from Source

```bash
# Debug build
cargo build

# Release build (optimized)
cargo build --release

# Run with logging
RUST_LOG=debug cargo run
```

### Dependencies

```toml
[dependencies]
eframe = "0.27"    # GUI framework
rodio = "0.17"     # Audio playback
rfd = "0.14"       # File dialogs
```

## ðŸ› Known Issues

- **ALSA Warnings**: You may see `ALSA lib pcm.c` warnings on Linux - these are harmless and don't affect functionality
- **File Format Support**: Currently supports MP3 and WAV files only

## ðŸ¤ Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

### Areas for Enhancement

- [ ] Add support for more audio formats (FLAC, OGG, etc.)
- [ ] Implement playlist functionality
- [ ] Add keyboard shortcuts
- [ ] Create shuffle and repeat modes
- [ ] Add equalizer controls

## ðŸ“„ License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## ðŸ™ Acknowledgments

- Thanks to the Rust community for excellent audio libraries
- Built with love using modern Rust practices
- Inspired by the need for a simple, fast audio player

---

**Made with ðŸ¦€ Rust** | **Enjoy your music with RustTune!** ðŸŽµ


