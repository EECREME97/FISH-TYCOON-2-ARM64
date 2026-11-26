# FISH-TYCOON-2-ARM64
PORT OF THE JAVA PHONE GAME FISH TYCOON2 MEANT FOR ARM64 DEVICES. 
Fish Tycoon 2 — Native ARM64 Port
A native, high-performance ARM64 reimplementation of the classic virtual aquarium sim Fish Tycoon 2: Virtual Aquarium (Last Day of Work).
No emulators. No wrappers. Just pure, compiled-for-ARM64 code breeding, selling, and thriving directly on your device.

https://via.placeholder.com/800x400?text=Replace+with+your+Fish+Tycoon+2+screenshot

📖 About the Game
Fish Tycoon 2: Virtual Aquarium is the beloved sequel to the original fish-breeding tycoon sim, developed by Last Day of Work (the studio behind Virtual Villagers and Virtual Families). The original Fish Tycoon debuted in 2004, and the sequel arrived in 2018, bringing the real-time aquarium experience to modern platforms.

The core fantasy is simple and endlessly addictive: start with a few eggs, breed exotic fish, sell them for profit, and build a thriving aquatic empire. The game unfolds in real time, meaning your fish grow, breed, and need care even while you’re away.

This project is a ground-up native ARM64 port of that modern classic. It preserves the relaxing real-time simulation loop and the joy of discovering new species, while replacing the original runtime with a lean, native engine built for ARM64 hardware.

🎮 Gameplay Explained
The goal of Fish Tycoon 2 is to breed, nurture, and sell fish to grow your store from a small-time merchant into the ultimate aquatic entrepreneur.

Mechanic	How it works
Breeding	Cross-breed fish with different body and fin types to discover new species. The game tracks over 400 unique fish across rarity tiers: Common, Uncommon, Rare, Very Rare, and Magic.
Selling & Economy	Sell bred fish for coins. Start small—selling low-priced fish—and reinvest slowly into better tanks and upgrades, or your fish may suffer.
Tank Management	Fish grow and live in real time. Keep tanks clean, feed your fish, and use magical zen plants and marine life to nurture and cure them.
Store Renovation	Spend earnings to renovate your storefront, unlock special surprises, and expand your fish empire.
Research & Upgrades	Research advertising, environment, and food to sustain rarer species and increase revenue.
Magic Fish	The ultimate goal: discover all 7 legendary Magic Fish of Isola, including the Fish of Fortune, the Fish of Curing, and the Fish of Mutation.
Assists	Hire a colorful mascot to draw crowds, decorate tanks with gorgeous items, and use power-ups to accelerate progress.
The game is designed to be checked in on throughout the day—a relaxing, low-pressure sim where progress happens at its own pace.

⚡ Why a Native ARM64 Port?
This is not an emulator or a compatibility layer. The simulation logic has been recompiled and optimized to run directly on ARM64 CPUs (Apple Silicon, modern Android devices, ARM64 Linux handhelds, etc.).

What that means for you:

Real-time without the runtime — the aquarium simulation runs natively, with no Java/emulator overhead draining battery.

Instant UI response — smooth tank navigation and breeding menus, with no input lag.

Crisp visuals at any resolution — from a phone screen to a desktop monitor, the fish and tanks render sharply.

Native save system — your aquarium’s progress is stored locally in a modern, portable format.

Touch, keyboard, and gamepad ready — play however you prefer.

🕹️ Controls
Action	Touch / Mouse	Keyboard	Gamepad
Select fish / tank	Tap	Arrow keys + Enter	D-pad / Left stick
Confirm / Interact	Tap	Enter	A / Cross
Open breeding menu	Tap “Breed” button	B	X / Square
Sell fish	Tap “Sell” button	S	Y / Triangle
Switch tanks	Swipe or tank tabs	Tab / Q	LB / RB
Pause / Menu	On-screen button	Esc	Start / Options
(Keyboard shortcuts are remappable in the settings menu.)

🛠️ Building from Source
Prerequisites
A C/C++ toolchain targeting ARM64 (e.g., aarch64-linux-gnu-gcc, Clang with --target=aarch64-linux-gnu, or Xcode for Apple Silicon).

CMake 3.20+ (or your preferred build system).

SDL2 or a comparable native windowing/input library.

Quick build (Linux ARM64)
bash
git clone https://github.com/yourusername/fish-tycoon-2-arm64.git
cd fish-tycoon-2-arm64
mkdir build && cd build
cmake .. -DCMAKE_BUILD_TYPE=Release
make -j$(nproc)
./fish-tycoon-2
Cross-compiling for Apple Silicon (macOS)
bash
cmake .. -DCMAKE_OSX_ARCHITECTURES=arm64 -DCMAKE_BUILD_TYPE=Release
make -j$(sysctl -n hw.ncpu)
Note: Replace yourusername with your actual GitHub username. If you use a different build system (Makefile, Meson, etc.), adjust the instructions accordingly.

📦 Downloads
Pre-built binaries are available on the Releases page.

Platform	Architecture	Format
Linux	ARM64	.tar.gz
macOS	Apple Silicon (ARM64)	.app / .dmg
Android	ARM64-v8a	.apk
🙏 Credits
Original Game: Fish Tycoon 2: Virtual Aquarium by Last Day of Work (Lead Designer: Arthur Humphrey).

Native ARM64 Port: [Your Name / Your Handle]

Special Thanks: The Last Day of Work team for two decades of virtual life sims, and the preservation community keeping classic mobile games alive.

This is a fan-made preservation project. It is not affiliated with or endorsed by Last Day of Work.

📄 License
The source code of this native port is released under the MIT License.
The original game assets and design remain the property of their respective copyright holders. This project is intended for educational and preservation purposes only.

⭐ Contributing
Found a bug? Want to add a breeding chart overlay, a tank-layout editor, or controller remapping?
Pull requests and issue reports are welcome. Please open an issue before submitting large changes.

If this project brought back memories of checking on your virtual fish between classes, consider giving it a ⭐ — it helps more people find the port.

