This guide will document the process of importing articles from OJS into Janeway using this plugin.

#### Install this plugin in OJS
1. If you haven't already, install OJS

2. Clone this repository into `/path/to/ojs/plugins/generic` using the command `git clone git@github.com:BirkbeckCTP/ojs-janeway.git janeway`

3. Open Manager > Plugins > Generic and enable the Janeway plugin

4. From the CLI run `php tools/upgrade.php upgrade

5. Go to Manager and select Janeway Export, the URL will now display

You can pass various arguments into the export plugin with the following format:

`http://localhost:8001/index.php/test/janeway/?request_type=`

The three types are in_review, in_editing and published eg:

`http://localhost:8001/index.php/test/janeway/?request_type=in_review`

