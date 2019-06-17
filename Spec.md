* Create repo
  * When given a folder makes a repo/modpack/mod/**/* 
  * Produces a repo file which has relative paths to the files
  * Instead of plain files mod, user can reference a mod with a absoluteRepoUrl.bin?modpack=modpack&mod=mod
  * Repo (filesystem) has folders=mods and a text file with properties
* Start a modpack
  * User defines list of repo and group urls
  * ModSink shows list of modpacks
  * User chooses server to start (including per-server params)
  * Build or start or start+connect
  * Game-specific options

Models:
* Repo
  * Name
  * Modpack[]
    * Name
    * Mod[]
      * Name
      * Files...
    * IServer[] - TBD
* ArmaServer
  * Name
  * IP
  * Port
  * QueryPort
  * AdditionalParams
  * Password