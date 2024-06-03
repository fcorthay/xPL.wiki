

= Home state =

The [http://en.wikipedia.org/wiki/XPL_Protocol xPL] home state device stores the current state of different devices
such as lights, shutters, etc…
This information can be retrieved by clients such as [https://en.wikipedia.org/wiki/Web_2.0 web 2.0] pages
in order to display the proper state of the devices to be controlled.

The state update is best controlled with the help of the [[install central|central xPL device]].

== Home state information ==

The home state information is stored in an [https://en.wikipedia.org/wiki/XML XML] file.
It is categorised in 4 hierarchy levels:
* the ''room''
* the ''kind'', such as <code>lights</code>, <code>shutters</code>, etc…
* the ''object'': an object of the kind given by an identifier, such as <code>table</code> for the lamp above the table
* the ''value'', such as <code>on</code> or <code>off</code>

The following example shows a possible content of <code>/home/control/Documents/Controls/state.xml</code>:
 <?xml version="1.0" encoding="ISO-8859-1"?>
 <state>
   <lounge name="lights" center="off" entry="off" stand="off" table="off" />
   <lounge name="shutters" center="up" east="up" west="up" />
   <lounge name="audio" balance="0" power="on" mute="off" source="CD" surround="stereoSub" volume="50" />
   <lounge name="screen" aspect="43" input="RGB" power="on" />
   <study name="lights" ceiling="off" stand="off" />
   <study name="shutters" window="louvresDown" />
   <study name="audio" balance="0" source="CD" power="off" volume="30" />
 </state>

The home state information is both updated and queried with the help of [https://en.wikipedia.org/wiki/XPL_Protocol#Protocol xPL messages].

== Home state status script ==

The [https://www.perl.org/ Perl] script requires the <code>libxml-simple-perl</code> library:
 sudo apt install -y libxml-simple-perl

Test the script:
 SCRIPTS_BASE_DIR=/home/control/Controls/xPL
 $SCRIPTS_BASE_DIR/central/xpl-homeState.pl -h
 $SCRIPTS_BASE_DIR/central/xpl-homeState.pl -vn home

In another terminal window, modify a value:
 SCRIPTS_BASE_DIR=/home/control/Controls/xPL
 $SCRIPTS_BASE_DIR/xPL-base/xpl-send.py -v -d state.basic room=study kind=lights object=ceiling value=on command=update
 $SCRIPTS_BASE_DIR/xpl-send.pl -v -c state.basic room=study kind=lights object=ceiling command=ask
 cat $SCRIPTS_BASE_DIR/central/state.xml  | grep 'study.*lights'

Modify a value and trigger an action:
 $SCRIPTS_BASE_DIR/xpl-send.pl -v -c state.basic room=study kind=lights object=ceiling value=off command=set
 cat $SCRIPTS_BASE_DIR/state.xml | grep 'study.*lights'
Additionally to updating the state file, this command will trigger an act message which can be used by the [central xPL device](http://www.dspc.ch/xPL/index.php/Install_central) to actually turn off the light.