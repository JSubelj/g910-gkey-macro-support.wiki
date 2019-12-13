# Current:
**RELEASE-0.2.4:**
  - Changed logger levet to INFO
  - g910-gkeys.service is now platform independant (no more /usr/local/bin vs /usr/bin)
  - Updated Troubleshooting wiki
  - Bugfix:
    - Changed 'is' keyword with '==' with string literals
    
# Older:

**RELEASE-0.2.3:**
  - Updated readme and wiki
  - When running now prints PID
  - Bugfix:
    - Fixed a bug causing the driver not shutting down

**RELEASE-0.2.2:**
  - Versioning fix
  - Added -v and --version flags to display version
  - Flags -v, --version and --help can now be executed as normal user
  - Project is now consistently named g910-gkeys (GitHub repo name stays the same)

**RELEASE-0.2.1:**
  - Hotfix: The driver could not find the keyboard on boot.

**RELEASE-0.2.0:**
  - New features: 
    - GKeys can now be used as modifiers
    - Disabling the GKey to FKey mapping is now done in the driver (g810-leds controller is no longer needed)
    - G910 Spark is now supported without any modification
    - New types of keys supported
  - Bugfixes:
    - Minor bugfixes