### Create a new Release Candidate in "telosys-tools-beta"

The new RC can be a new bundle created from scratch or an evolution of an existing bundle

For an evolution 
* In **"telosys-tools"**
  * **FORK** the current bundle repository from  **"telosys-tools"**  to  **"telosys-tools-beta"**
* In **"telosys-tools-beta"** 
  * **RENAME** the repository "-Rn" to "-RCn+1" 

### Publish a new Release in "telosys-tools"
In **"telosys-tools-beta"** 
  1. **CREATE A NEW RELEASE** in the repository 
     * Button "**Releases**" 
         * If first release 
            * "Create a new release"
            * Input the release name "Rn" and "Publish"
         * If not first release
            * "Draft a new release" 
            * Input the Tag name "Rn" and "Publish"
     * xxx
  2. **RENAME** the repository in order to set the final name "-RCn" to "-Rn" 
  3. **TRANSFER** the repository in "**telosys-tools**" 
     * Button "**Settings**" 
     * "Transfer ownership" ( Button "**Transfer**" )
     * Input : 
          * _Name of the repository to confirm_ 
          * _New owner's GitHub username_ : "telosys"
          * _Password_


