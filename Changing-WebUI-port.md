Qbittorrent doesn't handle it well when changing the default webUI port. If you change the port you will likely be greeted with a blank page served with an HTTP 401 response.<BR><BR> In order to get it to work, you need to change the default webUI port with a new variable:<BR>
-Remove the port mapping for 8080<BR>
-Add a new one with your new port preferred port<BR>
     -p 8085:8085<BR>
-Add a new variable called WEBUI_PORT and assign the new port to it<BR>
     -e "WEBUI_PORT"=8085<BR>
(This fix was found [here](https://lime-technology.com/forums/topic/59191-support-linuxserverio-qbittorrent/))

