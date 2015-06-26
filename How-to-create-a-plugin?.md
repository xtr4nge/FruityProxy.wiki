# Creating a dummy plugin

Folder structure

`FruityProxy/`
<br>&nbsp;&nbsp;     `|- content/`
<br>&nbsp;&nbsp;     `|- core/`
<br>&nbsp;&nbsp;     `|- logs/`
<br>&nbsp;&nbsp;     `|- modules/`
<br>&nbsp;&nbsp;     `|- plugins/`

<br>MITMproxy Inline Scripts documentation: 
<br>https://mitmproxy.org/doc/scripting/inlinescripts.html
<br>Examples: 
<br>https://github.com/mitmproxy/mitmproxy/tree/master/examples

<br>All plugins are stored in plugins folder, so we create a file called <b>Dummy.py</b> in the plugins folder.

<b>Path</b>: /usr/share/fruitywifi/www/modules/fruityproxy/includes/FruityProxy-master/<b>plugins</b>/


<br>`# Import Plugin class`
<br>`from plugins.plugin import Plugin`
<br>
<br>`# Import logging`
<br>`import logging`
<br>`fruityproxy_logger = logging.getLogger("fruityproxy")`
<br>
<br>`# Define the class name and pass Plugin as argument`
<br>`class Dummy(Plugin):`
<br>&nbsp;&nbsp;&nbsp;&nbsp;`name = "Dummy" # Assign a name to the plugin`
<br>&nbsp;&nbsp;&nbsp;&nbsp;`def request(self, flow):`
<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`fruityproxy_logger.debug("[Dummy] " + flow.request.host)`

<br>
<br>Done, We have our first plugin. The plugin will send the requested <b>host name</b> to the FruityProxy log file. 
<br>
<br>Now we need to add the plugin to the config file (fruityproxy.conf)

<b>Path</b>: /usr/share/fruitywifi/www/modules/fruityproxy/includes/FruityProxy-master/<b>fruityproxy.conf</b>

and add the following lines:

`[Dummy]`
<br>&nbsp;&nbsp;&nbsp;&nbsp;`    status = enabled`


restart FruityProxy module, and test it ;)