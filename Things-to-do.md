* the .deb is made with alien... should probably learn the right way to do that

* could rework argparse pass/fail logic with the resolve function to not limit the -m flag to not being last

* could clean up the RPM install... probably don't need the egg files, not sure the option to not have those generated with setup.py. might have to just make a simple .spec file by hand and abandon the setup.py method, or learn more about setup.py and make the .deb with that too?