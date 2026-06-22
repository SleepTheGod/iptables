# 🔥 IPTables Security Suite

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Bash](https://img.shields.io/badge/Bash-4.0+-green.svg)](https://www.gnu.org/software/bash/)
[![IPTables](https://img.shields.io/badge/IPTables-1.8+-blue.svg)](https://www.netfilter.org/)

> **A comprehensive interactive firewall management tool for Linux systems**

## 📋 Overview

IPTables Security Suite is an interactive Bash script designed to simplify the configuration and management of Linux firewall rules. It provides a user-friendly menu interface for implementing various security rules, protecting against common network attacks, and optimizing system performance.

## 🚀 Features

### 🛡️ Security Rules
- **Bogus TCP Flags Blocking** - Protect against malformed packet attacks
- **Spoofed Packet Prevention** - Block invalid source addresses
- **Invalid Packet Dropping** - Remove malformed network traffic
- **SSH Brute-Force Protection** - Rate limiting for SSH connections
- **Port Scanning Defense** - Detect and block port scans
- **RST Packet Limiting** - Prevent RST flood attacks
- **ICMP Blocking** - Control ICMP traffic

### ⚙️ System Optimization
- **Kernel Parameter Tuning** - Optimize network performance
- **Connection Tracking** - Efficient state tracking
- **Memory Management** - System resource optimization

### 🎨 Interactive Interface
- Color-coded output for better readability
- Progress indicators during startup
- Organized menu structure
- Real-time command execution feedback

## 📦 Installation

### Prerequisites
```bash
# Ensure you have root privileges
sudo su -

# Check if iptables is installed
iptables --version
```

### Installation Methods

#### Method 1: Quick Install
```bash
# Clone the repository
git clone https://github.com/SleepTheGod/iptables.git

# Navigate to directory
cd iptables

# Make script executable
chmod +x main.sh

# Run with root privileges
sudo ./main.sh
```

#### Method 2: Direct Download
```bash
# Download the script
wget https://raw.githubusercontent.com/SleepTheGod/iptables/main/main.sh

# Make executable
chmod +x main.sh

# Run
sudo ./main.sh
```

## 📖 Usage Guide

### Navigation Commands

| Command | Description |
|---------|-------------|
| `list` | Display all available security rules and options |
| `Main` | Return to the main menu |
| `Flush` | Clear all iptables rules |
| `Install` | Install/update iptables on your system |
| `DL` | Download and apply optimized sysctl configuration |

### Security Rule Categories

#### 🔒 L1: TCP Flag Protection
Protects against malformed TCP packets and various DoS attacks.

| Command | Rule Description |
|---------|------------------|
| `1` | Drop packets with no TCP flags set |
| `2` | Drop packets with FIN,SYN flags set |
| `3` | Drop packets with SYN,RST flags set |
| `4` | Drop packets with FIN,RST flags set |
| `5` | Drop packets with FIN,ACK flags set |
| `6` | Drop packets with ACK,URG flags set |
| `7` | Drop packets with ACK,FIN flags set |
| `8` | Drop packets with ACK,PSH flags set |
| `9` | Drop packets with ALL flags set |
| `10` | Drop packets with NONE flags set |
| `11` | Drop packets with FIN,PSH,URG flags |
| `12` | Drop packets with SYN,FIN,PSH,URG flags |
| `13` | Drop packets with SYN,RST,ACK,FIN,URG flags |

#### 🌐 L2: Spoofed Packets
Prevents IP spoofing attacks.

| Command | Rule Description |
|---------|------------------|
| `14` | Block 224.0.0.0/3 range |
| `15` | Block 169.254.0.0/16 (APIPA) |
| `16` | Block 172.16.0.0/12 (private) |
| `17` | Block 192.0.2.0/24 (TEST-NET) |
| `18` | Block 192.168.0.0/16 (private) |
| `19` | Block 10.0.0.0/8 (private) |
| `20` | Block 0.0.0.0/8 |
| `21` | Block 240.0.0.0/5 |
| `22` | Block 127.0.0.0/8 (loopback) |

#### 🚫 L3: Invalid Packets

| Command | Rule Description |
|---------|------------------|
| `23` | Drop all invalid connection states |

#### 🔑 L4: SSH Protection

| Command | Rule Description |
|---------|------------------|
| `24` | Track SSH connection attempts |
| `25` | Block SSH after 10 attempts in 60 seconds |

#### 🔍 L5: Port Scanning

| Command | Rule Description |
|---------|------------------|
| `26` | Create port-scanning chain |
| `27` | Limit RST responses |
| `28` | Drop detected port scans |

#### ⚡ L6: RST Protection

| Command | Rule Description |
|---------|------------------|
| `29` | Limit RST packets (2/sec) |
| `30` | Drop excessive RST packets |

#### 📊 L7: MSS Protection

| Command | Rule Description |
|---------|------------------|
| `31` | Drop unusual MSS values |

#### 🔄 L8: SYN Protection

| Command | Rule Description |
|---------|------------------|
| `32` | Block non-SYN new connections |

#### 🛠️ L9: Additional Rules

| Command | Rule Description |
|---------|------------------|
| `33` | Block ICMP traffic |
| `34` | Limit connections per IP (80) |
| `35` | Rate limit new connections |
| `36` | Drop excessive new connections |
| `37` | Drop fragmented packets |
| `38-39` | RST rate limiting |
| `40` | Exempt SYN from connection tracking |
| `41` | SYNPROXY protection |
| `42` | Drop invalid states |

#### 🎯 L10: ICMP/Blocking

| Command | Rule Description |
|---------|------------------|
| `43` | Block all ICMP |
| `44` | Remove ICMP rule for localhost |
| `45` | Remove ICMP rule for specific IP |
| `46` | Block specific IP |
| `47` | Block specific IP on specific port |

## 🎨 Visual Interface

The script features a visually enhanced interface with:
- Color-coded menu options
- ASCII art banner
- Live user count display
- Progress indicators
- Clear command categorization

## 📋 System Optimization

The `DL` command applies an optimized sysctl configuration that includes:
- TCP/IP stack optimization
- Connection tracking tuning
- Memory management settings
- Network performance improvements
- Security hardening parameters

## 🔧 Requirements

- Linux operating system
- Root/Administrator privileges
- Bash shell 4.0+
- IPTables installed
- `yum` or `apt-get` package manager (for installation)

## ⚠️ Important Notes

1. **Use with Caution**: Incorrect firewall rules can lock you out of your system
2. **Test First**: Test rules in a safe environment before production deployment
3. **Backup Rules**: Use `iptables-save > backup.rules` before making changes
4. **Persistence**: Rules are not persistent across reboots by default

## 💡 Tips

- **List Before Applying**: Always use the `list` command to review available options
- **Sequential Rules**: Rules are applied in order; be mindful of conflicting rules
- **Monitor Impact**: Use `iptables -L -v` to check rule impact
- **Make Permanent**: Use `iptables-save` and appropriate init scripts for persistence

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👨‍💻 Developer

**Taylor Christian Newsome**
- GitHub: [@SleepTheGod](https://github.com/SleepTheGod)
- Repository: [iptables](https://github.com/SleepTheGod/iptables)

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 🆘 Support

If you encounter any issues or have questions:
- Open an issue on [GitHub Issues](https://github.com/SleepTheGod/iptables/issues)
- Refer to the [IPTables Documentation](https://www.netfilter.org/documentation/)

---

<div align="center">
  <sub>Built with ❤️ for network security</sub>
</div>
