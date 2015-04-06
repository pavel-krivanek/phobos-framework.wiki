#summary Frequently asked questions.

= FAQ =

=== What is Phobos? ===

Phobos is a Smalltalk framework that provides binding between XULRunner and Pharo Smalltalk. 

=== What is XULRunner? ===

XULRunner is something like web browser but it renders XUL instead of HTML code. XUL is a XML based markup language that describes user iterface. All products by Mozilla including Firefox are based on XULRunner. It includes whole Gecko layout engine so you can combine XUL, HTML, SVG etc.

=== What is Pharo? === 

[http://www.pharo-project.org/home Pharo] is an open-source Smalltalk implementation. 

=== How Phobos works? ===

Phobos uses small XULRunner application written in JavaScript derived from [http://code.google.com/p/xuljet/ XULJet]. It starts Pharo image and starts to communicate to it using WebSockets. JavaScript and Smalltalk parts send messages to each other via this channel. Smalltalk sends UI description to XULRunner and JavaScript part sends user events back to Smalltalk image.

=== What platforms are supported ===

Linux, Mac OS X, Windows. All platforms that can run Pharo and XULRunner. It is not designed for mobile platforms.

=== What technologies are used on the JavaScript side? ===

XULRunner, [http://code.google.com/p/xuljet/ XULJet]

=== What technologies are used on the Smalltalk side? ===

Pharo, CogVM, Zinc, Grease, Seaside continuations, JSON

=== Is Pharo the only supported Smalltalk implementation? ===

It can run on Squeak with WebClient installed too. But port to other Smalltalk implementation should be possible. Mainly and Gemstone/S needs it. 

=== Where can I download Phobos ===

Easiest way how to start to play with Phobos is to download a PhobosDemo application bundle for your platform from this site. If you want the latest code, use Jenkins builds:
 * [https://ci.inria.fr/pharo-contribution/view/Phobos/] (PhobosDemo-Linux, PhobosDemo-Mac or PhobosDemo-Windows)

=== Is Phobos a Seaside application? ===

Not, Phobos requires only continuations from the Seaside framework. But the rendering style is very similar to Seaside. Phobos is based on components.

=== Is the Pharo server running on localhost? ===

Yes. It can run as client-server intranet or internet application with multiple clients connected to the single image too.

=== What TCP/IP port is used? ===

By default the port number 46528 is used. But every application should use own unique port. On some platforms you may fight to firewall issues.

=== When I start Phobos demo application, the Pharo window is opened too. How to avoid this behavior? ===

Currently the CogVM cannot run in headless mode on OSX and Windows. You should support CogVM development to provide it.

=== How to start to develop own application based on Phobos? ===

 * firstly take some recent Pharo 2.0 image and load dependencies:

{{{
Gofer it
  url: 'http://mc.stfx.eu/ZincHTTPComponents';
  package: 'Zinc-HTTP';
  package: 'Zinc-FileSystem';
  package: 'Zinc-Tests';
  package: 'Zinc-WebSocket-Core';
  load.

Gofer new
  squeaksource: 'Seaside30';
  package: 'Grease-Core';
  package: 'Grease-Pharo-Core';  
  package: 'Seaside-Pharo-Continuation';
  load.  

Gofer new
  squeaksource: 'SCouchDB';
  package: 'JSON';
  load.  

Gofer new
  smalltalkhubUser: 'PavelKrivanek' project: 'Phobos';
  package: 'Phobos-Core';
  package: 'Phobos-XUL';
  package: 'Phobos-HTML';
  package: 'Phobos-Demo';
  load. 
}}}

 * study PharoDemo application code

 * create own subclass of PhobosApplication and start it.

{{{
| app |
app := PhobosDemo new.
app start.
}}}

 * use archive for your platform and change the line in defaults/preferences/prefs.js file. With this change the XULRunner will start main window directly without the splash screen so the XULRunner will not start own Pharo instance. 

{{{
pref("toolkit.defaultChromeURI", "chrome://myapp/content/templates/main.xul");
}}} 

 * change application and vendor information in application.ini

 * run XULRunner with -jsconsole argument. It shows the JavaScript console

=== Why menus on OSX are not displayed in the main menu bar? ===

Menus processing on Mac is very different from other platforms and XULRunner doesn't work well with them. In most cases it doesn't show them at all. So on OSX the menubars are replaced by toolbars in Phobos. 

=== What is the strange Linux specific styles settings in the code? ===

"Gnome fascists" do not display lines around groupboxes (XULRunner uses GTK). It is not the error of XULRunner, this is a property. This hack forces them to display.

=== Why the name Phobos ===

Native GTK binding for Pharo is named Mars (currently still not released). Phobos is a small companion of Mars. 

=== How chatty is the communication between the browser and the image? ===

Quite a lot. The XUL is not sent to the client as XML string but in form of JSON objects. But not all user events are sent from client to the server. JavaScript sends only messages about execution of specified callbacks (for example 'oncommand' event for buttons). Some operations require several messages between client and the server.

=== What are all the files in the application bundles ===
The structure of XULRunner bundles is described on MDN:
 * [https://developer.mozilla.org/en-US/docs/XULRunner/Deploying_XULRunner_1.8.]
 * [https://developer.mozilla.org/en-US/docs/XULRunner/Creating_custom_app_bundles_for_Mac_OS_X]
In Phobos it is complicated by the inclusion of the CogVM

You may look at configurations of jobs on Jenkins server to see how the bundles are created:
 * https://ci.lille.inria.fr/pharo/view/Phobos/job/PhobosDemo-Windows/configure

=== How to test the OmniBrowser binding for Phobos? ===

 * take fresh Pharo 1.4 image
 * install OmniBrowser

{{{
Gofer it
    squeaksource: 'MetacelloRepository';
    package: 'ConfigurationOfOmniBrowser';
    load.

(ConfigurationOfOmniBrowser
    project version: #stable) load: #( 'Dev' 'Dev Tests').
}}}

 * install Phobos and prerequisites:

{{{
Gofer it
  url: 'http://mc.stfx.eu/ZincHTTPComponents';
  package: 'Zinc-HTTP';
  package: 'Zinc-FileSystem';
  package: 'Zinc-Tests';
  package: 'Zinc-WebSocket-Core';
  load.

Gofer new
  squeaksource: 'Seaside30';
  package: 'Grease-Core';
  package: 'Grease-Pharo-Core';  
  package: 'Seaside-Pharo-Continuation';
  load.  

Gofer new
  squeaksource: 'SCouchDB';
  package: 'JSON';
  load.  

Gofer new
  url: 'http://smalltalkhub.com/mc/PavelKrivanek/Phobos/main';
  package: 'Phobos-Core';
  package: 'Phobos-XUL';
  package: 'Phobos-HTML';
  package: 'Phobos-Demo';
  package: 'Phobos-OmniBrowser';
  load.
}}}

 * get latest JavaScript part from the Git repository:
  [http://code.google.com/p/phobos-framework/source/checkout]

 * take Demo bundle for your platform
  [http://code.google.com/p/phobos-framework/downloads/list]

 * replace _content_ directory from the bundle with the Git version

 * change the line in defaults/preferences/prefs.js file. With this change the XULRunner will start main window directly without the splash screen so the XULRunner will not start own Pharo instance. 

{{{
pref("toolkit.defaultChromeURI", "chrome://myapp/content/templates/main.xul");
}}} 

 * run the image

 * select classic Browser as the default browser. You do not want to have OmniBrowser as default Morphic browser when do you use different OBPlatform. 

 * activate OBPhobosPlatform
{{{
OBPlatform  current: OBPhobosPlatform new
}}}

 * start the server
{{{
app := PhobosLauncher new.
app start.
}}}

 * start the XULRunner (attention, the application bundle may be cached on OSX if you started Demo application before)

=== How to install Phobos to Squeak? ===

In Squeak WebClient is used instead of Zinc. To load Phobos to Squeak evaluate:
{{{
(Installer repository: 'http://www.squeaksource.com/WebClient')
  addPackage: 'WebClient-Core';
  install.

(Installer repository: 'http://www.squeaksource.com/Seaside30')
  addPackage: 'Grease-Core';
  addPackage: 'Grease-Pharo-Core';  
  addPackage: 'Seaside-Pharo-Continuation';
  install.  

(Installer repository: 'http://www.squeaksource.com/SCouchDB')
  addPackage: 'JSON';
  install.  

(Installer repository: 'http://smalltalkhub.com/mc/PavelKrivanek/Phobos/main')
  addPackage: 'Phobos-Core';
  addPackage: 'Phobos-XUL';
  addPackage: 'Phobos-HTML';
  addPackage: 'Phobos-Demo';
  addPackage: 'Phobos-WebClient';
  install.
}}}

To start the server evaluate:

{{{
app := PhobosDemo new.
app start.
}}}