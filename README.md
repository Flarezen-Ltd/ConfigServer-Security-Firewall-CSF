# ConfigServer Security & Firewall (CSF)

A comprehensive iptables firewall and security suite for Linux servers with Login Failure Daemon (LFD) for intrusion detection.

## Installation

### Quick Installation from GitHub

```bash
git clone https://github.com/your-username/csf.git
cd csf
sudo sh install.sh
```

### Standard Installation

1. Download and extract:
```bash
cd /usr/src
rm -fv csf.tgz
wget https://download.configserver.com/csf.tgz
tar -xzf csf.tgz
cd csf
```

2. Run the appropriate installer for your system:
```bash
sudo sh install.sh  # Auto-detects control panel
```

### Control Panel Specific Installations

CSF provides dedicated installers for various control panels:

#### cPanel
```bash
sudo sh install.cpanel.sh
```

#### DirectAdmin
```bash
sudo sh install.directadmin.sh
```

#### InterWorx
After installation, enable CSF plugin:
1. Install CSF:
```bash
sudo sh install.interworx.sh
```
2. Enable in InterWorx > NodeWorx > Plugins > csf

#### CWP (CentOS Web Panel)
```bash
sudo sh install.cwp.sh
```

#### CyberPanel
```bash
sudo sh install.cyberpanel.sh
```

#### VestaCP
```bash
sudo sh install.vesta.sh
```

#### Generic/Custom Servers
```bash
sudo sh install.generic.sh
```

### Post-Installation Testing

Test whether you have the required iptables modules:
```bash
perl /usr/local/csf/bin/csftest.pl
```

Don't worry if you cannot run all features, so long as the script doesn't report any FATAL errors.

### Prerequisites

#### Required Perl Modules

**RPM-based systems (RHEL/CentOS/Fedora):**
```bash
yum install perl-libwww-perl.noarch perl-LWP-Protocol-https.noarch perl-GDGraph perl-Math-BigInt.noarch
```

**APT-based systems (Debian/Ubuntu):**
```bash
apt-get install libwww-perl liblwp-protocol-https-perl libgd-graph-perl
```

**Via CPAN:**
```bash
perl -MCPAN -eshell
cpan> install LWP LWP::Protocol::https GD::Graph
```

#### System Requirements

- Kernel logging daemon (klogd) must be enabled
- VPS servers running RedHat/CentOS v5 should check `/etc/init.d/syslog` and ensure klogd lines are not commented out
- If you change syslog configuration, restart the service

### Removing Conflicting Firewalls

**Important:** Do not run other iptables firewall scripts alongside CSF. If you previously used APF+BFD, remove them:
```bash
sh /usr/local/csf/bin/remove_apf_bfd.sh
```

## Configuration

### Main Configuration Files

- `/etc/csf/csf.conf` - Main configuration file
- `/etc/csf/readme.txt` - Comprehensive documentation
- `/etc/csf/csf.allow` - IP whitelist
- `/etc/csf/csf.deny` - IP blacklist
- `/etc/csf/csf.ignore` - IPs to ignore in lfd

### Web Interface

CSF includes a web-based user interface accessible through supported control panels or standalone installation.

#### Webmin Module Installation

To install/upgrade the CSF webmin module:

1. Install CSF as above
2. In Webmin:
   - Go to Webmin > Webmin Configuration > Webmin Modules
   - Select "From local file"
   - Choose `/usr/local/csf/csfwebmin.tgz`
   - Click "Install Module"

## Features

- **Auto-configuration:** Preconfigured for major control panels with standard ports
- **SSH Protection:** Automatic SSH port detection and configuration  
- **IP Auto-whitelisting:** Your connected IP is automatically whitelisted during installation
- **Login Failure Daemon:** Real-time intrusion detection and blocking
- **Port Knocking:** Advanced port access control
- **Directory Watching:** Monitor file system changes
- **Process Tracking:** Monitor and control system processes
- **Connection Tracking:** Track and limit connections
- **Web UI:** Browser-based management interface
- **Email Alerts:** Comprehensive notification system
- **Cluster Support:** Manage multiple servers
- **Country Blocking:** Block traffic by geographic location

## Testing and Validation

After installation, run the test script to verify functionality:
```bash
perl /usr/local/csf/bin/csftest.pl
```

Check CSF status:
```bash
csf -v  # Version info
csf -l  # List current rules
```

## Uninstallation

### Standard Uninstallation
```bash
cd /etc/csf
sh uninstall.sh
```

### Control Panel Specific Uninstallation

- **CWP:** `sh uninstall.cwp.sh`
- **CyberPanel:** `sh uninstall.cyberpanel.sh`  
- **DirectAdmin:** `sh uninstall.directadmin.sh`
- **InterWorx:** `sh uninstall.interworx.sh`
- **VestaCP:** `sh uninstall.vesta.sh`
- **Generic:** `sh uninstall.generic.sh`

## Quick Commands

```bash
csf -s    # Start firewall
csf -f    # Flush/stop firewall  
csf -r    # Restart firewall
csf -a IP # Allow IP address
csf -d IP # Deny IP address
csf -tr IP # Temporarily allow IP for 1 hour
csf -td IP # Temporarily deny IP for 1 hour
```

## Support and Documentation

- Configuration guide: `/etc/csf/readme.txt`
- Log files: `/var/log/lfd.log`
- Official website: http://www.configserver.com
- Support: sales@waytotheweb.com

## License

Copyright 2006-2023, Way to the Web Limited