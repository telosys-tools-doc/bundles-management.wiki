### Create a new Release Candidate in "telosys-tools-beta"

The new RC can be a **new** bundle created from scratch or an **evolution** of an existing bundle

For a **new** bundle
* In **"telosys-tools-beta"** 
  * Just create a new repository 
    * Click on "New Repository"
    * Choose a name ending with `-RC1` (first Release Candidate)

For an **evolution** of an existing bundle
* In **"telosys-tools-beta"** 
  * Ensure that the repository doesn't exist (even with another release suffix)
  * If it exists check it has been published and remove it
* In **"telosys-tools"**
  * Select the wanted bundle repository 
  * **FORK** the current bundle repository from  **"telosys-tools"**  to  **"telosys-tools-beta"**
     * "**Fork**" button 
     * Select the destination, in this case "**telosys-tools-beta**". If a destination is not selectable it means the repository already exists in this organisation) 
* In **"telosys-tools-beta"** 
  * **RENAME** the repository suffix `-Rn` to `-RCn+1` ( eg rename `mybundle-R2` to `mybundle-RC3` )

Now you can work on the new "Release Candidate" until it's ready for publication...

### Publish a new Release in "telosys-tools"
In **"telosys-tools-beta"** 
  * **CREATE A NEW RELEASE** in the repository 
     * Button "**Releases**" 
         * If first release 
            * "_Create a new release_"
         * If not first release
            * "_Draft a new release_" 
         * Input the "_Tag version_" "**Rn**" and "**Publish**"
  * **RENAME** the repository in order to set the final name ( change suffix "-RCn" to "-Rn" )
     * Button "**Settings**" 
     * Change the "Repository name" (eg "_mybundle-R3_")  and "**Rename**"

In **"telosys-tools"** 
* Ensure that the repository does not exist (even with another release suffix)
* If the repository exists remove it (or move it to "telosys-tools-archive" to keep it)

In **"telosys-tools-beta"** 
  * **TRANSFER** the repository in "**telosys-tools**" 
     * Button "**Settings**" 
     * "_Transfer ownership_" ( Button "**Transfer**" )
     * Input : 
          * _Name of the repository to confirm_ 
          * _New owner's GitHub username_ : "telosys-tools"
          * _Password_