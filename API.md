In order to use Nexus' API you first have to add the Nexus.jar file to your external .jar files. Then you got to grab an instance of the NexusAPI by adding the following code:

	    @Listener
	    public void onServerStarting(GameStartingServerEvent event) {
	    	
            NexusAPI api;

	    	Optional<NexusAPI> optional = game.getServiceManager().provide(NexusAPI.class);
	    	if(optional.isPresent()) api = optional.get();

	    }

Don't forget to add Nexus as a depency: **dependencies = "required-after:Nexus"**

	@Plugin(id = "example", name = "example plugin", dependencies = "required-after:Nexus")

Thats it! You can find all the API functions [here](https://github.com/CuebyteGit/Nexus/tree/master/src/main/java/me/cuebyte/nexus/api)