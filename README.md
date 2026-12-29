# Neo-Geo AES ROM Set Collection

A comprehensive collection of Neo-Geo Advanced Entertainment System (AES) ROMs for use with compatible emulators.

![neo-geo-aes-romset Architecture](docs/architecture.svg)

<details>
<summary>Technical Architecture &amp; Audit Flowchart (Mermaid)</summary>

```mermaid
flowchart TB
    subgraph Entry["1. Entry & Interface (Source)"]
        UI["Root Entry"]
    end
    subgraph Core["2. Audited Code Modules"]
        Logic["garou, samsho3, tpgolf"]
    end
    subgraph Data["3. State, Assets & Integrations"]
        Store["Local Runtime"]
        Audit["[AUDIT] No CI/CD workflow (.github/workflows)"]
    end
    UI -->|"Invokes / Events"| Logic
    Logic -->|"Reads / Writes"| Store
    Logic -.->|"Audit Finding"| Audit
```

</details>

## ⚠️ Legal Disclaimer

**IMPORTANT:** This ROM collection is provided for archival and educational purposes only. 

- You must own the original game cartridges to legally use these ROM files
- These ROMs should only be used if you have purchased the original games
- Downloading or using ROMs for games you do not own may be illegal in your jurisdiction
- The creators of this collection assume no responsibility for misuse of these files
- Please respect intellectual property rights and support original game developers

## 📋 Complete Game List (130 Games)

### Fighting Games
- **aof** - Art of Fighting
- **aof2** - Art of Fighting 2
- **aof3** - Art of Fighting 3: The Path of the Warrior
- **bakatono** - Bakatono
- **breakers** - Breakers
- **fatfury1** - Fatal Fury: King of Fighters
- **fatfury2** - Fatal Fury 2
- **fatfury3** - Fatal Fury 3: Road to the Final Victory
- **fatfursp** - Fatal Fury Special
- **garou** - Garou: Mark of the Wolves
- **kizuna** - Kizuna Encounter
- **kof94** - The King of Fighters '94
- **kof95** - The King of Fighters '95
- **kof96** - The King of Fighters '96
- **kof97** - The King of Fighters '97
- **kof98** - The King of Fighters '98: The Slugfest
- **kof99** - The King of Fighters '99: Millennium Battle
- **kof2000** - The King of Fighters 2000
- **kof2001** - The King of Fighters 2001
- **kof2002** - The King of Fighters 2002
- **kof2003** - The King of Fighters 2003
- **kotm** - King of the Monsters
- **kotm2** - King of the Monsters 2
- **lastblad** - The Last Blade
- **lastbld2** - The Last Blade 2
- **matrim** - Matrimelee
- **rbff1** - Real Bout Fatal Fury
- **rbff1a** - Real Bout Fatal Fury Special
- **rbff2** - Real Bout Fatal Fury 2: The Newcomers
- **rbffspec** - Real Bout Fatal Fury Special
- **rotd** - Rage of the Dragons
- **samsho** - Samurai Shodown
- **samsho2** - Samurai Shodown II
- **samsho3** - Samurai Shodown III
- **samsho4** - Samurai Shodown IV: Amakusa's Revenge
- **samsho5** - Samurai Shodown V
- **samsh5sp** - Samurai Shodown V Special
- **savagere** - Savage Reign
- **svc** - SNK vs. Capcom: SVC Chaos
- **wakuwak7** - Waku Waku 7

### Shoot 'em Up / Action
- **2020bb** - 2020 Super Baseball
- **alpham2** - Alpha Mission II
- **androdun** - Andro Dunos
- **aodk** - Aggressors of Dark Kombat
- **b2b** - Bang Bang Busters
- **blazstar** - Blazing Star
- **bstars** - Baseball Stars
- **bstars2** - Baseball Stars 2
- **burningf** - Burning Fight
- **crsword** - Crossed Swords
- **cyberlip** - Cyber-Lip
- **doubledr** - Double Dragon
- **eightman** - Eight Man
- **fbfrenzy** - Football Frenzy
- **galaxyfg** - Galaxy Fight: Universal Warriors
- **gowcaizr** - Gowcaizer
- **gpilots** - Ghost Pilots
- **kabukikl** - Kabuki Klash
- **karnovr** - Karnov's Revenge
- **magdrop2** - Magical Drop II
- **magdrop3** - Magical Drop III
- **maglord** - Magician Lord
- **mahretsu** - Mahjong Kyo Retsuden
- **mslug** - Metal Slug
- **mslug2** - Metal Slug 2
- **mslug3** - Metal Slug 3
- **mslug4** - Metal Slug 4
- **mslug5** - Metal Slug 5
- **mslugx** - Metal Slug X
- **mutnat** - Mutation Nation
- **nam1975** - NAM-1975
- **ncombat** - Ninja Combat
- **ncommand** - Ninja Commando
- **ninjamas** - Ninja Master's
- **overtop** - Over Top
- **pulstar** - Pulstar
- **ridhero** - Riding Hero
- **roboarmy** - Robo Army
- **sengoku** - Sengoku
- **sengoku2** - Sengoku 2
- **sengoku3** - Sengoku 3
- **shocktr2** - Shock Troopers 2nd Squad
- **socbrawl** - Soccer Brawl
- **sonicwi2** - Sonic Wings 2
- **sonicwi3** - Sonic Wings 3
- **spinmast** - Spinmaster
- **stakwin** - Stakes Winner
- **stakwin2** - Stakes Winner 2
- **strhoop** - Street Hoop
- **superspy** - The Super Spy
- **tophuntr** - Top Hunter: Roddy & Cathy
- **trally** - Thrash Rally

### Sports & Puzzle
- **bjourney** - Blue's Journey
- **joyjoy** - Joy Joy Kid
- **lbowling** - League Bowling
- **legendos** - Legend of Success Joe
- **lresort** - Last Resort
- **minasan** - Minasan
- **mosyougi** - Shougi no Tatsujin
- **neocup98** - Neo Geo Cup '98
- **quizdai2** - Quiz Dai Sousasen
- **quizdais** - Quiz Daisousa Sen: The Last Count Down
- **quizkof** - Quiz King of Fighters
- **ragnagrd** - Ragnagard
- **ssideki** - Super Sidekicks
- **ssideki2** - Super Sidekicks 2
- **ssideki3** - Super Sidekicks 3: The Next Glory
- **ssideki4** - Ultimate 11: The Super Sidekicks
- **tpgolf** - Top Player's Golf
- **turfmast** - Neo Turf Masters
- **twinspri** - Twinkle Star Sprites
- **viewpoin** - Viewpoint
- **wh1** - World Heroes
- **wh2** - World Heroes 2
- **wh2j** - World Heroes 2 Jet
- **whp** - World Heroes Perfect
- **wjammers** - Windjammers

### 3countb
- **3countb** - 3 Count Bout

## 🔧 Technical Documentation

### ROM File Formats

Neo-Geo ROMs use specific naming conventions to identify different components:

| File Extension | Purpose | Typical Size |
|----------------|---------|--------------|
| **.lo** | System BIOS/ROM | 131 KB (128 KB) |
| **.c1, .c2, .c3...** | Character graphics ROMs (sprites) | 1-4 MB each |
| **.m1** | Z80 audio processor ROM | 131 KB (128 KB) |
| **.p1** | 68000 main CPU program ROM | 1-2 MB |
| **.s1** | Fixed graphics ROM (text/UI) | 131 KB (128 KB) |
| **.v1, .v2, .v3...** | Sound PCM ROMs (audio samples) | 1-4 MB each |
| **.sp1, .sp2** | Special/Protection ROMs | Variable |

### BIOS Files

Each game directory includes multiple BIOS variants for different regions and features:

#### Universe BIOS (uni-bios)
- **uni-bios_1_0.rom** through **uni-bios_3_2.rom** - Community-developed BIOS with enhanced features
- **uni-bios_1_2o.rom**, **uni-bios_2_3o.rom** - OEM variants
- Features: Region switching, debug modes, cheat menus

#### Regional BIOS
- **asia-s3.rom** - Asian region BIOS
- **japan-j3.bin** - Japanese region BIOS
- **vs-bios.rom** - Versus mode BIOS (for arcade cabinets)

#### System Files
- **sfix.sfix** - System fix ROM (required for proper operation)
- **sm1.sm1** - System M1 ROM (audio system)
- **v2.bin** - Alternative system BIOS
- **000-lo.lo** - Main system BIOS/ROM

#### Special ROMs
- **sp-1v1_3db8c.bin** - Special protection ROM
- **sp-45.sp1** - Special ROM (524 KB)
- **sp-e.sp1**, **sp-j2.sp1**, **sp-s.sp1**, **sp-s2.sp1**, **sp-u2.sp1** - Regional special ROMs
- **sp1.jipan.1024** - Japanese special ROM

## 🎮 Recommended Emulators

### MAME (Multiple Arcade Machine Emulator)
- **Platform:** Windows, macOS, Linux, Android
- **Accuracy:** High (cycle-accurate emulation)
- **Setup:** Easy to use with proper ROM paths
- **Recommended for:** Authentic arcade experience

### FB Alpha (Final Burn Alpha)
- **Platform:** Windows, macOS, Linux, Android
- **Accuracy:** High
- **Performance:** Excellent on lower-end systems
- **Recommended for:** Balance of accuracy and performance

### RetroArch (with Neo Geo Core)
- **Platform:** Windows, macOS, Linux, Android, iOS, consoles
- **Cores:** FB Alpha, MAME 2003, MAME 2010
- **Features:** Shaders, rewind, netplay, achievements
- **Recommended for:** Modern features and customization

### NeoRAGEx
- **Platform:** Windows only
- **Accuracy:** Medium
- **Performance:** Excellent on older hardware
- **Recommended for:** Older Windows systems

## 📥 Emulator Setup Instructions

### MAME Setup

1. **Download MAME**
   - Visit: https://www.mamedev.org/release.html
   - Download the latest version for your OS

2. **Install ROMs**
   - Create a `roms` folder in your MAME directory
   - Copy game folders (e.g., `kof94`, `mslug`) to the `roms` folder
   - Ensure each game folder contains all required ROM files

3. **Configure MAME**
   ```bash
   # Create mame.ini
   mame -createconfig
   
   # Edit mame.ini to set ROM path
   rompath roms
   ```

4. **Run Games**
   ```bash
   # List available Neo Geo games
   mame -listfull | grep neo
   
   # Run a specific game
   mame kof94
   ```

### RetroArch Setup

1. **Download RetroArch**
   - Visit: https://www.retroarch.com/
   - Download for your platform

2. **Install Core**
   - Open RetroArch
   - Go to: Load Core → Download Core
   - Install: FB Alpha or MAME 2003 Plus

3. **Configure ROM Directory**
   - Settings → Directory → File Browser
   - Set your Neo-Geo ROM directory

4. **Load Games**
   - Load Core → Select FB Alpha
   - Load Content → Select game folder
   - Select the main ROM file (usually .p1)

### FB Alpha Standalone Setup

1. **Download FB Alpha**
   - Visit: https://fbalpha.com/
   - Download for your platform

2. **Organize ROMs**
   - Create a `roms` folder
   - Copy game folders to `roms` directory

3. **Configure**
   - Settings → Directories → ROMs
   - Point to your ROMs folder

4. **Play**
   - File → Load Game
   - Select game from list

## ⚙️ Configuration Tips

### BIOS Selection
- Use **uni-bios_3_2.rom** for most features and compatibility
- Select BIOS in emulator settings before loading games
- Some games require specific regional BIOS for proper language

### Controls
- Neo-Geo standard layout: A, B, C, D buttons
- Common mapping:
  - A: Light punch/kick
  - B: Medium punch/kick
  - C: Heavy punch/kick
  - D: Taunt/特殊

### Video Settings
- **Resolution:** 320×224 (original)
- **Aspect Ratio:** 4:3
- **Scanlines:** Recommended for authentic look
- **Filters:** CRT filters enhance retro experience

### Audio
- **Sample Rate:** 48000 Hz recommended
- **Sync:** Enable audio sync to prevent stuttering
- **Volume:** 70-80% for balanced output

## 🔍 Troubleshooting

### Common Issues

**"Missing Files" Error**
- Ensure all ROM files are present in the game folder
- Verify file names match exactly (case-sensitive)
- Check that BIOS files are in the correct location

**"BIOS Not Found"**
- Confirm BIOS files are in the game folder or emulator BIOS directory
- Try different BIOS versions (uni-bios_3_2 recommended)
- Verify file integrity (should be 131 KB for most BIOS files)

**Graphics Glitches**
- Update graphics drivers
- Try different video renderers (OpenGL, Direct3D, Vulkan)
- Disable hardware acceleration if issues persist

**Audio Issues**
- Enable audio sync in emulator settings
- Check sample rate configuration
- Verify audio device is properly configured

**Performance Issues**
- Use FB Alpha or MAME 2003 for better performance
- Disable shaders and filters
- Reduce internal resolution
- Close background applications

**Controller Not Working**
- Configure input in emulator settings
- Try different controller API (XInput, DInput)
- Check controller connection and drivers

## 💻 System Requirements

### Minimum Requirements
- **CPU:** Dual-core 2.0 GHz
- **RAM:** 2 GB
- **GPU:** Integrated graphics with OpenGL 2.0 support
- **Storage:** 5 GB for ROM set
- **OS:** Windows 7+, macOS 10.12+, Linux (modern distro)

### Recommended Requirements
- **CPU:** Quad-core 3.0 GHz
- **RAM:** 4 GB
- **GPU:** Dedicated graphics with OpenGL 3.0+ support
- **Storage:** 10 GB for ROM set + emulator
- **OS:** Windows 10+, macOS 11+, Linux (Ubuntu 20.04+)

## 📚 Additional Resources

- **Neo-Geo Development:** http://www.neogeodev.org/
- **MAME Documentation:** https://docs.mamedev.org/
- **RetroArch Wiki:** https://wiki.libretro.com/
- **Universe BIOS:** http://unibios.free.fr/

## 🤝 Contributing

This is a ROM archive collection. For issues with specific games or emulators, please refer to the respective emulator communities and documentation.

## 📄 License

This ROM collection is provided as-is for archival purposes. Individual games are copyrighted by their respective developers and publishers. Please ensure you own the original game cartridges before using these ROM files.

---

**Last Updated:** June 2026  
**Total Games:** 130  
**Total Size:** ~5 GB
