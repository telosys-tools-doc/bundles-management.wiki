### Create a new Release Candidate in "telosys-tools-beta"

The new RC can be a new bundle created from scratch or an evolution of an existing bundle

For an evolution 
* In **"telosys-tools-beta"** 
  * Ensure that the repository doesn't exist (even with another release suffix)
  * If it exists remove it
* In **"telosys-tools"**
  * Select the wanted bundle repository 
  * **FORK** the current bundle repository from  **"telosys-tools"**  to  **"telosys-tools-beta"**
     * "**Fork**" button 
     * Select the destination, in this case "**telosys-tools-beta**"
* In **"telosys-tools-beta"** 
  * **RENAME** the repository "-Rn" to "-RCn+1" ( eg "_mybundle-R2_" to "_mybundle-RC3_" )

### Publish a new Release in "telosys-tools"
In **"telosys-tools"** 
* Ensure that the repository does not exist (even with another release suffix)
* If the repository exists remove it or move it in "telosys-tools-archive"

In **"telosys-tools-beta"** 
  * **CREATE A NEW RELEASE** in the repository 
     * Button "**Releases**" 
         * If first release 
            * "_Create a new release_"
            * Input the release name "**Rn**" and "**Publish**"
         * If not first release
            * "_Draft a new release_" 
            * Input the Tag name "**Rn**" and "**Publish**"
     * xxx
  * **RENAME** the repository in order to set the final name "-RCn" to "-Rn" 
     * Button "**Settings**" 
     * Change the "Repository name" (eg "_mybundle-R3_")  and "**Rename**"
  * **TRANSFER** the repository in "**telosys-tools**" 
     * Button "**Settings**" 
     * "_Transfer ownership_" ( Button "**Transfer**" )
     * Input : 
          * _Name of the repository to confirm_ 
          * _New owner's GitHub username_ : "telosys-tools"
          * _Password_
