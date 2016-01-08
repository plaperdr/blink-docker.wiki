Bugs
- Be able to run Blink outside the Blink repo folder (Environment path)
- Fix Italic random default fonts (I get Firefox with italic font in 90% of the cases !)
- Fix Tor activated by default bug(Sometimes Tor is activated by default and I don't understand German !)
- Check interaction docker container/sound output (Blink kills my sound output !)
- For slow connections, find a way not to use sudo or to use it only once (meta-container? add user to docker group "usermod -a -G docker user1"?)

Feature requests
- Make a browser panel with options (Tor proxy, refresh, see current fingerprint)
- Synchronize history between environments
- Add a button in a blink extension to ask for a new browser (instead of exiting the browser and restarting blink)
- Add option to keep a certain set of browsers
- Add a Desktop shortcut for easy launch (and replace default browser for those who want it)
- Add a conf file to select specific plugins/browsers/os (change the pool of elements in which Blink picks, put a default one and have the ability for the user to define its own file)
- Add Coffee break mode or automatic generation of environments (for those who do not close their browsers -> timer? pop-up to ask for restart? detection of inactivity? ==> Use of the idle API (coming in Firefox 45 with webExtensions))
- Have a new version of Firefox/Chrome faster (Less time between updates)
- Windows/Mac support
- Generation of Windows environment
- Have a way to visualize the current generated fingerprint

Installation
- Use a Makefile for the installation

Ideas
- Open a new browser when I open a new window (or tab)