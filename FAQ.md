#### Some keys on my keyboard does not work or produces incorrect symbol

x11clone uses the "raw keyboard" approach. This means that the active keyboard layout in the server display session must be set to the desired layout. If x11clone is used in a [ThinLinc](https://www.cendio.com/thinlinc/what-is-thinlinc) session, the layout in that session should also match. 

#### Does x11clone work with GPU accelerated Amazon EC2 images?
Yes. Use [G3 instances](https://aws.amazon.com/ec2/instance-types/g3/) and a Linux distribution such as RHEL. Install the basic packages with:

    # yum groupinstall "Server with GUI"

Since the X11 protocol does not work very well over the Internet, [ThinLinc](https://www.cendio.com/thinlinc/what-is-thinlinc) or a similar solution is recommended.

#### Is it possible to redirect audio?
In general, this is not possible since the X11 protocol only handles graphics. However, if x11clone is used from a [ThinLinc](https://www.cendio.com/thinlinc/what-is-thinlinc) session on the same machine, this is possible by running the applications through `tl-env`. Example:

    tl-env -d firefox http://youtube.com

#### How do I connect to a remote machine, for example a VDI machine? 
Assuming x11clone is installed on the remote machine and you can connect through SSH, use a command line such as:

    ssh -Y my-target-machine "/usr/local/bin/x11clone :0"

Optionally, if you want to start a new Xserver if no server is running, use a command like:

    ssh -Y my-target-machine "/usr/local/bin/x11clone --start xinit /usr/bin/mate-session -- /usr/bin/X :0"

#### Is it possible to use x11clone against a headless system (no monitor)?
Yes, this is possible, but in some cases, some configuration is necessary. See also https://virtualgl.org/Documentation/HeadlessNV. Also, if you have a hard time configuring available resolutions etc, one option is to use a hardware dongle like this one: 

https://www.amazon.com/FREEGENE-Graphics-Display-Detection-Monitor/dp/B0746HRZ3J

#### Is it possible to use x11clone with multiple Xservers on the same system (multiseat)?
Yes, this is possible. See https://wiki.archlinux.org/index.php/xorg_multiseat for more information on configuration.

#### My Linux system does not allow users to start a Xserver

In order to allow ordinary users to start X sessions, some configuration is needed. On Debian, `/etc/X11/Xwrapper.config` should have:

    allowed_users=anybody

Additionally, in some cases it is necessary to use:

    needs_root_rights=yes

See https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=856351.

On RHEL/CentOS, the solution from https://access.redhat.com/solutions/24464 must be used:

    --- /etc/pam.d/xserver.org      2017-11-14 16:12:42.000000000 +0100
    +++ /etc/pam.d/xserver  2018-01-29 09:24:26.248241330 +0100
    @@ -1,5 +1,6 @@
     #%PAM-1.0
     auth       sufficient  pam_rootok.so
    -auth       required    pam_console.so
    -account    required    pam_permit.so
    +auth       sufficient   pam_console.so  
    +auth       sufficient   pam_permit.so  
    +account    sufficient   pam_permit.so  
     session    optional    pam_keyinit.so force revoke

On SLES12, edit /etc/permissions.local and uncomment the last line:

    /usr/bin/Xorg                 root:root       4711

Then run:

    # chkstat --system --set