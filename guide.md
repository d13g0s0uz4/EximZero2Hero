# Mastering Exim Internet Mailer: Zero to Hero Guide for Ubuntu

## Introduction

Exim is a flexible, powerful Mail Transfer Agent (MTA) designed to work efficiently on systems permanently connected to the Internet. This comprehensive guide takes you from installation through advanced configuration, based on the official Exim specification.

---

## Part 1: Building and Installing Exim

### Step 1: Prerequisites and System Preparation

Before starting, ensure your Ubuntu system is updated and has necessary build tools:

```bash
sudo apt-get update
sudo apt-get install -y build-essential perl pkg-config
sudo apt-get install -y libpcre2-dev libgnutls28-dev libssl-dev
```

**Why these packages?**

- `build-essential`: Provides the C compiler and build tools needed for compilation
- `libpcre2-dev`: PCRE2 library is mandatory for Exim's regular expression handling
- `libgnutls28-dev` and `libssl-dev`: Optional TLS/SSL libraries (choose one or both)

### Step 2: Download and Unpack Exim

Get the latest Exim source code:

```bash
cd /tmp
wget https://ftp.exim.org/pub/exim/exim4/exim-4.98.1.tar.gz
tar xzf exim-4.98.1.tar.gz
cd exim-4.98.1
```

After unpacking, you'll have a directory structure with:

- `Local/` - Empty directory for your local configuration
- `src/` - Source files
- `doc/` - Documentation
- `scripts/` - Build scripts
- `exim_monitor/` - Monitor application source

### Step 3: Create the Build Configuration File

Copy the template configuration file and edit it:

```bash
cp src/EDITME Local/Makefile
nano Local/Makefile
```

**Essential settings you MUST configure:**

```makefile
# 1. Location of the runtime configuration file
CONFIGURE_FILE=/etc/exim4/exim.conf

# 2. Directory where Exim binaries will be installed
BIN_DIRECTORY=/usr/exim/bin

# 3. Exim user and group
EXIM_USER=mail
EXIM_GROUP=mail

# 4. Spool directory location
SPOOL_DIRECTORY=/var/spool/exim

# 5. Log file location
LOG_FILE_PATH=/var/log/exim/%s.log

# 6. Message log support (recommended)
MESSAGE_LOGS=yes
```

**Optional but recommended settings:**

```makefile
# Enable TLS/SSL support (choose one)
USE_OPENSSL=yes
TLS_LIBS=-lssl -lcrypto

# Or alternatively, use GnuTLS:
# USE_GNUTLS=yes
# TLS_LIBS=-lgnutls -ltasn1 -lgcrypt

# Enable content scanning (virus/spam checking)
# WITH_CONTENT_SCAN=yes

# Enable support for specific lookups
LOOKUP_LSEARCH=yes
LOOKUP_DSEARCH=yes

# Set hostname detection
PRIMARY_HOSTNAME=mail.example.com
```

### Step 4: Compile Exim

From the main Exim directory, compile the binary:

```bash
make
```

The build process will:

1. Detect your operating system and architecture
2. Create a build directory (e.g., `build-Linux-x86_64`)
3. Compile the main Exim binary and utility programs

**Troubleshooting compilation errors:**

If the build fails, check for:

- Missing PCRE2 development files: Install with `sudo apt-get install libpcre2-dev`
- Missing TLS libraries: Ensure you have either OpenSSL or GnuTLS development files
- Compilation output issues: Run `FULLECHO='' make -e` to see full compiler output

### Step 5: Pre-Installation Setup

Before installing, create the necessary system user and directories:

```bash
# Create mail user and group
sudo useradd -r -s /bin/false mail

# Create required directories
sudo mkdir -p /etc/exim4
sudo mkdir -p /var/spool/exim
sudo mkdir -p /var/log/exim

# Set ownership and permissions
sudo chown mail:mail /var/spool/exim
sudo chmod 750 /var/spool/exim
sudo chown mail:mail /var/log/exim
sudo chmod 750 /var/log/exim
```

### Step 6: Install Exim

Install the compiled binaries (must be run as root):

```bash
sudo make install
```

This command:

1. Copies the Exim binary to the BIN_DIRECTORY
2. Creates a version-specific binary name (e.g., `exim-4.98.1-1`)
3. Creates a symlink from `exim` to the binary
4. Installs utility programs
5. Copies or creates the default configuration file

**Verify the installation:**

```bash
/usr/exim/bin/exim -bV
```

You should see output showing:

```
Exim version 4.98.1 ...
Support for: ... [list of features] ...
```

---

## Part 2: Understanding Exim's Architecture

### Message Flow Overview

When Exim processes mail, it follows this sequence:

1. **Receiving**: Message accepted from local process or SMTP connection
2. **Storage**: Message stored in spool directory (-H for header/envelope, -D for data)
3. **Routing**: Each recipient address passed to routers to determine delivery method
4. **Transport**: Message delivered via assigned transport (local file, pipe, or SMTP)
5. **Logging**: All actions logged to main log and per-message log files
6. **Cleanup**: Spool files deleted after successful delivery or bounce

### Key Components

**Routers**: Determine how to deliver an address
- Accept router: Assigns address to a transport
- DNS lookup router: Queries MX records for remote domains
- Redirect router: Handles aliases and forward files

**Transports**: Actually deliver messages
- Appendfile: Delivers to local mailbox files
- Pipe: Passes message to a local program
- SMTP: Sends message to remote host

**ACLs (Access Control Lists)**: Control what Exim accepts
- Pre-SMTP controls (connection, HELO)
- Per-recipient controls (RCPT)
- Per-message controls (DATA)

---

## Part 3: Configuration Fundamentals

### Step 7: Create a Basic Configuration File

Exim uses a runtime configuration file specified during build (default `/etc/exim4/exim.conf`). Create a basic configuration:

```bash
sudo nano /etc/exim4/exim.conf
```

Here's a minimal working configuration:

```exim
# Exim Configuration File

################################################################################
# MAIN CONFIGURATION SETTINGS
################################################################################

primary_hostname = mail.example.com
qualify_domain = example.com
qualify_recipient = example.com

# Trusted users who can specify any sender address
trusted_users = mail

# Listening configuration
local_interfaces = 127.0.0.1 : [::1]

# SMTP banner
smtp_banner = $smtp_active_hostname ESMTP Exim $version_number

# Resource control
smtp_accept_max = 20
smtp_accept_max_per_host = 5
message_size_limit = 50M

# Logging
log_selector = +all

# Create message logs (per-message log files)
message_logs = true

################################################################################
# ACCESS CONTROL LIST (ACL) DEFINITIONS
################################################################################

begin acl

# ACL for SMTP connection
acl_check_connect:
  accept

# ACL for MAIL command
acl_check_mail:
  accept

# ACL for RCPT command - controls relay policy
acl_check_rcpt:
  accept local_parts = postmaster
  accept domains = example.com
  accept hosts = 127.0.0.1
  deny message = Relay not permitted

# ACL for DATA command
acl_check_data:
  accept

################################################################################
# ROUTER CONFIGURATION
################################################################################

begin routers

# Router 1: Handle local users
localuser:
  driver = accept
  condition = ${if exists{/etc/passwd}{yes}{no}}
  local_parts = lsearch;/etc/passwd
  transport = local_delivery

# Router 2: Handle remote domains via DNS
dnslookup:
  driver = dnslookup
  domains = ! +local_domains
  transport = remote_smtp
  ignore_target_errors

################################################################################
# TRANSPORT CONFIGURATION
################################################################################

begin transports

# Local delivery transport
local_delivery:
  driver = appendfile
  file = /var/mail/$local_part
  user = $local_user
  group = mail
  mode = 0660
  format = unix

# Remote SMTP transport
remote_smtp:
  driver = smtp
  hosts_require_auth =
  tls_verify_certificates = system

################################################################################
# DEFAULT RETRY RULES
################################################################################

begin retry

*      *           F,2h,15m;  G,16h,1h,1.5;  F,4d,6h
*      *@mx.*      G,16h,1h,1.5;

################################################################################
# REWRITE RULES
################################################################################

begin rewrite

# No rewriting needed for basic setup

################################################################################
# AUTHENTICATOR CONFIGURATION
################################################################################

begin authenticators

# Basic plaintext authenticator for testing
basic_auth:
  driver = plaintext
  public_name = PLAIN
  server_condition = ${if eq{$auth1}{user}{yes}{no}}
  server_set_id = $auth1
```

### Step 8: Validate Configuration Syntax

Test your configuration file for syntax errors:

```bash
/usr/exim/bin/exim -bV -C /etc/exim4/exim.conf
```

If successful, you'll see Exim version information. If there are errors, fix them before proceeding.

### Step 9: Test Basic Message Routing

Test that Exim correctly routes addresses:

```bash
/usr/exim/bin/exim -bt user@example.com
/usr/exim/bin/exim -bt user@remote.example.com
```

The output shows which router accepts each address and which transport would deliver it.

---

## Part 4: Starting and Managing the Exim Daemon

### Step 10: Launch the Exim Daemon

Start Exim as a listening daemon with queue runner:

```bash
sudo /usr/exim/bin/exim -bd -q15m
```

**Option explanation:**

- `-bd`: Start daemon listening for incoming SMTP connections
- `-q15m`: Run queue runner every 15 minutes to retry deferred messages

**Verify the daemon is running:**

```bash
ps aux | grep exim
netstat -tulnp | grep 25
```

You should see Exim listening on port 25 (SMTP).

### Step 11: Configure Startup via systemd

Create a systemd service file for automatic startup:

```bash
sudo nano /etc/systemd/system/exim4.service
```

Add the following content:

```ini
[Unit]
Description=Exim Internet Mailer
After=network.target

[Service]
Type=notify
ExecStart=/usr/exim/bin/exim -bd -q15m
ExecReload=/bin/kill -HUP $MAINPID
KillMode=process
Restart=on-failure
RestartSec=5s

[Install]
WantedBy=multi-user.target
```

Enable and start the service:

```bash
sudo systemctl daemon-reload
sudo systemctl enable exim4
sudo systemctl start exim4
sudo systemctl status exim4
```

### Step 12: Send a Test Message

Send a test message to verify end-to-end delivery:

```bash
echo "Subject: Test message
To: user@example.com

This is a test message." | /usr/exim/bin/exim -v user@example.com
```

The `-v` option shows verbose output of the delivery process.

### Step 13: Monitor the Message Queue

View queued messages:

```bash
/usr/exim/bin/exim -bp
```

This shows all messages currently on the queue with delivery status.

**Force delivery of a specific message (if stuck):**

```bash
sudo /usr/exim/bin/exim -M <message-id>
```

**Freeze a message (prevent delivery attempts):**

```bash
sudo /usr/exim/bin/exim -Mf <message-id>
```

**Remove a message from queue:**

```bash
sudo /usr/exim/bin/exim -Mrm <message-id>
```

---

## Part 5: Access Control Lists (ACLs)

### Step 14: Implement Relay Control

Modify your ACL configuration to control who can relay mail through your server:

```exim
acl_check_rcpt:
  # Always accept mail for local domains
  accept domains = example.com : +local_domains
  
  # Accept from authenticated users
  accept authenticated = *
  
  # Accept from localhost
  accept hosts = 127.0.0.1 : [::1]
  
  # Accept from internal network
  accept hosts = 192.168.1.0/24
  
  # Deny everything else (prevent relay)
  deny message = Relay not permitted
```

### Step 15: Add Sender Verification

Verify sender addresses before accepting mail:

```exim
acl_check_mail:
  warn condition = ${if defined{$sender_address}}
       log_message = Sender: $sender_address from $sender_host_address
  
  require verify = sender
  
  accept
```

### Step 16: Add Recipient Verification

Verify recipients to catch invalid addresses early:

```exim
acl_check_rcpt:
  # Accept postmaster
  accept local_parts = postmaster
  
  # Accept for local domains
  accept domains = example.com
         verify = recipient
  
  # Other conditions...
```

---

## Part 6: SMTP Authentication

### Step 17: Configure TLS/SSL

Enable encrypted connections. First, generate certificates:

```bash
# Generate self-signed certificate (for testing)
sudo openssl req -x509 -newkey rsa:2048 -keyout /etc/exim4/exim.key \
  -out /etc/exim4/exim.crt -days 365 -nodes \
  -subj "/CN=mail.example.com"

sudo chown mail:mail /etc/exim4/exim.key /etc/exim4/exim.crt
sudo chmod 600 /etc/exim4/exim.key
```

Add TLS configuration to main section:

```exim
# TLS Configuration
tls_advertise_hosts = *
tls_certificate = /etc/exim4/exim.crt
tls_privatekey = /etc/exim4/exim.key
```

### Step 18: Configure SMTP Authentication

Add a plaintext authenticator:

```exim
begin authenticators

# Plaintext AUTH using a file
plain_auth:
  driver = plaintext
  public_name = PLAIN
  server_condition = ${lookup{$auth1}lsearch{/etc/exim4/users}{$value}{no}}
  server_set_id = $auth1
```

Create a users file with credentials:

```bash
sudo nano /etc/exim4/users
```

Add entries in format `username:passwordhash`:

```
user1:pass1
user2:pass2
```

Set proper permissions:

```bash
sudo chmod 600 /etc/exim4/users
sudo chown mail:mail /etc/exim4/users
```

### Step 19: Advertise Authentication Only on TLS

Modify authenticator to advertise only when connection is encrypted:

```exim
plain_auth:
  driver = plaintext
  public_name = PLAIN
  server_advertise_condition = ${if eq{$tls_in_cipher}{}{no}{yes}}
  server_condition = ${lookup{$auth1}lsearch{/etc/exim4/users}{yes}{no}}
  server_set_id = $auth1
```

---

## Part 7: Local Delivery

### Step 20: Configure Local Mailbox Delivery

Set up proper local delivery configuration:

```exim
begin transports

local_delivery:
  driver = appendfile
  file = /var/mail/$local_part
  user = mail
  group = mail
  mode = 0660
  format = unix
  check_string = "From "
  escape_string = ">From "
  delivery_date_add
  envelope_to_add
  return_path_add
```

The options do the following:

- `file`: Path to mailbox file
- `user`/`group`: System user/group ownership
- `mode`: File permissions (0660 = rw-rw----)
- `format = unix`: Standard Unix mailbox format
- `check_string`/`escape_string`: Handle "From " line escaping
- `*_add`: Add standard headers to delivered mail

### Step 21: Support .forward Files

Enable user-level forwarding. Add to routers:

```exim
begin routers

# Check for .forward files before local delivery
user_forward:
  driver = redirect
  check_local_user
  file = $home/.forward
  allow_fail
  allow_defer
  
localuser:
  driver = accept
  local_parts = lsearch;/etc/passwd
  transport = local_delivery
```

Users can now create `~/.forward` files to redirect or filter mail.

---

## Part 8: Remote Delivery Configuration

### Step 22: Configure DNS Lookups

Ensure proper DNS resolution for MX records:

```exim
begin routers

dnslookup:
  driver = dnslookup
  domains = ! +local_domains
  transport = remote_smtp
  ignore_target_errors
  no_more
```

### Step 23: Configure SMTP Transport for Relay

Set up remote SMTP delivery with retry policy:

```exim
begin transports

remote_smtp:
  driver = smtp
  hosts_require_auth =
  tls_verify_certificates = system
  hosts_try_auth = *
  port = 25
```

### Step 24: Implement Retry Rules

Configure when to retry failed deliveries:

```exim
begin retry

# Pattern: domain   error-type   retry-rule

# Retry most errors: try after 2h/15min, then daily for 4 days
*                    *            F,2h,15m;  G,16h,1h,1.5;  F,4d,6h

# Special handling for specific mail servers
mx.gmail.com         *            G,16h,1h,1.5

# Never retry host lookup errors
*                    H            F,1h,15m

# Temporary DNS errors
*                    R            F,1h,15m
```

Retry rule format: `pattern error-type time-rules`

- `F` = Fixed time interval
- `G` = Gradual backoff
- `R` = Random time
- `H` = Host errors
- `D` = Domain errors

---

## Part 9: Logging and Monitoring

### Step 25: Configure Logging

Set up comprehensive logging:

```exim
# In main configuration section

# Log selector - what to log
log_selector = +all -skip_delivery -delivery_size

# Log file paths
log_file_path = /var/log/exim/%s.log
# %s is replaced by: mainlog, paniclog, or rejectlog

# Message-specific logs (one per message)
message_logs = true

# Timezone in logs
log_timezone = true
```

**Log selector options:**

- `+all`: Log everything
- `-skip_delivery`: Don't log when delivering without routing
- `+received`: Log when messages received
- `+delivered`: Log deliveries
- `+failed`: Log delivery failures
- `+rejected`: Log rejected messages

### Step 26: Monitor Logs in Real-Time

View live log output:

```bash
sudo tail -f /var/log/exim/mainlog
```

**View main events:**

```bash
grep "Completed" /var/log/exim/mainlog | tail -20
```

**Check for delivery failures:**

```bash
grep "Failed delivery" /var/log/exim/mainlog
```

**View authentication attempts:**

```bash
grep "authenticator" /var/log/exim/mainlog
```

### Step 27: Use Exim Utilities for Analysis

**Check what Exim is currently doing:**

```bash
/usr/exim/bin/exiwhat
```

**List queue in summary form:**

```bash
/usr/exim/bin/exiqsumm
```

**Extract information from logs:**

```bash
/usr/exim/bin/exigrep "pattern" /var/log/exim/mainlog
```

**Find individual message retry times:**

```bash
/usr/exim/bin/exinext user@domain.example
```

---

## Part 10: Advanced Configuration Topics

### Step 28: Add System-Wide Message Filtering

Create a system filter for global mail processing:

```bash
sudo nano /etc/exim4/system.filter
```

Example system filter:

```exim
# Bounce messages claiming to be from addresses in certain domains
if $sender_address_domain is example.com and
   $sender_address_local_part matches "^(MAILER-DAEMON|postmaster|root)$"
then
  fail "Spoofed bounce message rejected"
endif

# Discard messages claiming to be from certain domains
if $sender_address_domain is example.com and
   $header_from: does not contain $sender_address
then
  logwrite "Possible spoofing: From header doesn't match sender"
endif

# Add a header
headers add "X-Scanned: Yes"
```

Reference it in main configuration:

```exim
system_filter = /etc/exim4/system.filter
system_filter_user = mail
```

### Step 29: Configure Virtual Domains

Set up support for multiple domains:

```exim
# In main configuration
domainlist local_domains = example.com : example.org : example.net

# In routers
virtual_user:
  driver = accept
  domains = +local_domains
  local_parts = lsearch;/etc/exim4/virtual
  transport = local_delivery
  user = mail
```

Create the virtual users file:

```bash
sudo nano /etc/exim4/virtual
```

Format: `localpart@domain`

```
admin@example.com
webmaster@example.org
support@example.net
```

### Step 30: Implement Rate Limiting

Limit message rates per sender in ACLs:

```exim
acl_check_rcpt:
  # Rate limit: maximum 10 messages per 30 minutes per sender
  deny ratelimit = 10/30m/strict/sender_address
       message = Sender rate limit exceeded
  
  # Rate limit: maximum 100 recipients per hour
  deny ratelimit = 100/1h/strict/sender_address
       log_message = Recipient rate limit exceeded
       condition = ${if >{$recipients_count}{1}}
  
  accept
```

---

## Part 11: Troubleshooting Guide

### Common Issues and Solutions

**Issue 1: Mail not being delivered locally**

```bash
# Check if user exists
grep username /etc/passwd

# Check router configuration
/usr/exim/bin/exim -bt username@example.com

# Verify spool directory permissions
ls -la /var/spool/exim
```

**Issue 2: Remote deliveries failing**

```bash
# Test DNS MX lookup manually
dig mx example.com

# Check if SMTP transport is working
telnet mail.example.com 25

# View delivery log for specific message
/usr/exim/bin/exim -Mvl <message-id>
```

**Issue 3: Messages stuck in queue**

```bash
# View queue details
/usr/exim/bin/exim -bp

# Force retry of oldest message
sudo /usr/exim/bin/exim -qff

# View why message is deferred
/usr/exim/bin/exim -Mvh <message-id>
```

**Issue 4: High memory or CPU usage**

```bash
# Limit simultaneous processes
queue_run_max = 5
smtp_accept_max = 20

# Reload configuration
sudo systemctl reload exim4
```

**Issue 5: Authentication not working**

```bash
# Test authentication with -bh
/usr/exim/bin/exim -bh 127.0.0.1

# Check authenticator configuration
/usr/exim/bin/exim -bV | grep authenticators
```

### Enable Debug Logging

For detailed troubleshooting, enable debug output:

```bash
# Send test message with debug output
/usr/exim/bin/exim -d+route,+auth -v user@example.com

# Debug routing only
/usr/exim/bin/exim -d-all+route -bt user@example.com

# Process message with full debug
sudo /usr/exim/bin/exim -d -M <message-id>
```

Debug categories: `route`, `auth`, `acl`, `lookup`, `expand`, `all`

---

## Part 12: Performance Tuning

### Step 31: Optimize Configuration for Load

Adjust these settings based on your server capacity:

```exim
# Incoming SMTP settings
smtp_accept_max = 50              # Max concurrent connections
smtp_accept_max_per_host = 10     # Per-host limit
smtp_accept_max_per_connection = 10  # Per-connection limit

# Queue runner settings  
queue_run_max = 10                # Max parallel queue runners
remote_max_parallel = 5           # Parallel SMTP to same domain

# Resource checks
check_spool_space = 100M          # Minimum spool space
check_log_space = 50M             # Minimum log space
check_spool_inodes = 100          # Minimum spool inodes

# Message size limit
message_size_limit = 100M

# Connection timeouts
smtp_receive_timeout = 5m
receive_timeout = 5m
```

### Step 32: Enable Split Spool Directory

For systems with many messages, split spool across directories:

```exim
# In Local/Makefile during build, or in configuration:
split_spool_directory = true
```

This distributes messages across 62 subdirectories for better filesystem performance.

---

## Part 13: Final Integration and Best Practices

### Step 33: Make Exim Your System MTA

Set up symbolic links so Exim is called by default:

```bash
sudo rm -f /usr/sbin/sendmail /usr/lib/sendmail
sudo ln -s /usr/exim/bin/exim /usr/sbin/sendmail
```

Applications sending mail via `/usr/sbin/sendmail` will now use Exim.

### Step 34: Test Full Mail Flow

1. **Test local delivery:**

```bash
echo "Test message" | /usr/exim/bin/exim -v localuser
```

2. **Test remote delivery:**

```bash
echo "Test message" | /usr/exim/bin/exim -v user@gmail.com
```

3. **Check message routing:**

```bash
/usr/exim/bin/exim -bt user@example.com user@remote.example.com
```

4. **Verify authentication:**

```bash
/usr/exim/bin/exim -bh 127.0.0.1
ehlo localhost.localdomain
auth plain [base64 encoded credentials]
```

### Best Practices Summary

1. **Security**
   - Always use TLS for SMTP connections
   - Implement strict relay policies in ACLs
   - Verify sender addresses
   - Keep Exim updated with security patches

2. **Reliability**
   - Configure appropriate retry rules
   - Monitor queue and logs regularly
   - Implement rate limiting to prevent abuse
   - Test configuration changes before deployment

3. **Performance**
   - Adjust connection and queue limits based on hardware
   - Use split spool directory for large volumes
   - Monitor resource usage (CPU, memory, disk)
   - Implement DNS caching if possible

4. **Maintainability**
   - Document your configuration changes
   - Use clear, meaningful domain and router names
   - Implement comprehensive logging
   - Keep configuration files organized

---

## Conclusion

You now have a fully functional Exim mail server running on Ubuntu. This guide covered:

- Building and installing Exim from source
- Creating basic and advanced configurations
- Setting up routing and delivery
- Implementing authentication and TLS
- Configuring access control lists
- Monitoring and troubleshooting
- Performance optimization

Continue to review the official Exim specification for deeper understanding of specific features and advanced configurations suited to your unique requirements.

**Key resources:**
- Official Exim Specification: https://www.exim.org/exim-html-current/doc/html/spec_html/index.html
- Exim Community: https://www.exim.org/
- Log analysis: `/usr/exim/bin/exigrep` and related utilities
- Configuration testing: Use `-bV`, `-bt`, `-bh` options regularly

Happy mailing!
