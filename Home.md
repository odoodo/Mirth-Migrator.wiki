<h2>Log into Mirth Migrator</h2>

After opening <i>http://<b>&lt;MIRTH SERVER&gt;</b>:1339/mirthMigrator</i> (where **Mirth Server** is the Mirth instance running Mirth Migrator) the initial login dialog appears:
![image](https://github.com/user-attachments/assets/a54073ae-4cba-402a-90ed-814e262e9519)

There you enter the username and password of a user of the Mirth instance on which Mirth Migrator is installed.

<h2>Configure Mirth Instances</h2>

After the first successful login, Mirth Migrator will automatically open the configuration screen. Amongst others, this screen allows to configure the Mirth instances for which you would like to manage the migration:
![image](https://github.com/user-attachments/assets/e98c15c0-abaf-45da-9366-fc32de6b9b1c)

You will need to **specify a name**<img src="https://github.com/user-attachments/assets/6f641cc5-519f-43aa-92a0-0b315a6e8c19" height="18" id="1"> and (optionally) a description<img src="https://github.com/user-attachments/assets/f466b0af-1f7b-407f-88bf-3fafab1714c2" height="18" id="2"> **for each Mirth instance**. 

Further, the **the DNS name or IP**<img src="https://github.com/user-attachments/assets/0d534137-9f2a-45a9-834a-f3a71ee8391d" height="18" id="3"> **and port**<img src="https://github.com/user-attachments/assets/2a3b82b4-f1ee-4e6e-8dbd-f7c3b8945fc1" height="18" id="4"> on which the **Mirth API** is accessible are required. _The default port is 8443._

You also need to **add a user account that exists on the Mirth instance** and will be used to access the API. To do this, **enter the username**<img src="https://github.com/user-attachments/assets/8c1427a0-fb7d-4e4e-9c48-c2474cb613b6" height="18" id="5"> **and password**<img src="https://github.com/user-attachments/assets/d0740670-8c59-45b4-bb07-042dabef9000" height="18" id="6"> of a Mirth user on that instance. _It may be useful to create a special user to be used for automated activities._ 

**Each Mirth instance can be associated with a specific environment**<img src="https://github.com/user-attachments/assets/539eff71-59a3-4977-b63f-8b44342cee2b" height="18" id="7">, such as development, test, or production. If additional environments are required, they can be configured in the Environments tab<img src="https://github.com/user-attachments/assets/539eff71-59a3-4977-b63f-8b44342cee2b" height="18" id="7">.

**Additional Mirth instances** can be configured using the **Add button**<img src="https://github.com/user-attachments/assets/65134c0e-84b4-4a1a-8d6b-1a1d395323ec" height="18" id="8">. 

**When you are finished configuring, press the Close button**<img src="https://github.com/user-attachments/assets/4f970d79-7ea2-4449-8f8e-f59f682d5e81" height="18" id="9"> to exit the configuration screen. All changes are automatically saved.

<h2>Select Component Type</h2>

After the configuration section is closed, the screen appears as follows:
![image](https://github.com/user-attachments/assets/33e2d5b7-2bba-4a0a-8b1f-9979144f59f7)
Now you can select the **type of component you want to migrate**. Either **Channels**<img src="https://github.com/user-attachments/assets/6f641cc5-519f-43aa-92a0-0b315a6e8c19" height="18" id="1"> **or Code Templates/Functions**<img src="https://github.com/user-attachments/assets/f466b0af-1f7b-407f-88bf-3fafab1714c2" height="18" id="2">. The component type can be changed at any time.


**On the right** side you will see a **list of configured environments**<img src="https://github.com/user-attachments/assets/0d534137-9f2a-45a9-834a-f3a71ee8391d" height="18" id="3">. Mirth instances will appear in the color of their environment.

The <img src="https://github.com/user-attachments/assets/f8bfc5bd-63de-4cb7-ae7b-2cda941114d5" height="14" id="cogwheel">-**button**<img src="https://github.com/user-attachments/assets/2a3b82b4-f1ee-4e6e-8dbd-f7c3b8945fc1" height="18" id="4"> in the upper right corner **allows you to access the configuration** section at any time.

<h2>Select Mirth Instances</h2>

When the component type has been selected, 2 select-boxes appear, for determining the Mirth instances between which the migration should take place:
![image](https://github.com/user-attachments/assets/b3b87ac2-0db6-440d-a506-9ca75b2b6e69)

There you **select your Mirth instance A**<img src="https://github.com/user-attachments/assets/6f641cc5-519f-43aa-92a0-0b315a6e8c19" height="18" id="1"> **or instance B**<img src="https://github.com/user-attachments/assets/f466b0af-1f7b-407f-88bf-3fafab1714c2" height="18" id="2">. The names of the Mirth instances are marked in the color of the environment they belong to.

The initial caching may take a moment. After that, depending on your choice, either the channels or the code templates/functions of the respective Mirth instances will be displayed.

**At the top** you can see **general information**<img src="https://github.com/user-attachments/assets/0d534137-9f2a-45a9-834a-f3a71ee8391d" height="18" id="3"> such as the **server name**, the **number of component groups and components**, and the **Mirth version**. _(It is possible to migrate between different Mirth versions.)_

Below the general information, the components are listed. The **first column** contains the **name**<img src="https://github.com/user-attachments/assets/2a3b82b4-f1ee-4e6e-8dbd-f7c3b8945fc1" height="18" id="4"> of the component (channel or code template or function) or group (channel group or code template library). 

The **second column** contains **information**<img src="https://github.com/user-attachments/assets/8c1427a0-fb7d-4e4e-9c48-c2474cb613b6" height="18" id="5"> about the component. This information is displayed by moving the mouse pointer over the <img src="https://github.com/user-attachments/assets/bfb640f3-3c63-4bec-a3ac-d3c1cdce01b8" id="info">-button. _(the information is taken from the channel description or function javascript header)_

The **third column** shows the **last modification date**<img src="https://github.com/user-attachments/assets/539eff71-59a3-4977-b63f-8b44342cee2b" height="18" id="7"> of the component and the **last column**<img src="https://github.com/user-attachments/assets/65134c0e-84b4-4a1a-8d6b-1a1d395323ec" height="18" id="8"> shows it's **version**.

<h4>Warning Triangle <img src="https://github.com/user-attachments/assets/b32501f1-a80d-43f7-9720-9b83f30f0646" id="warning"> in Info Column</h4>

 It is further possible that an **additional warning triangle**<img src="https://github.com/user-attachments/assets/d0740670-8c59-45b4-bb07-042dabef9000" height="18" id="6"> is **displayed in the info column**<img src="https://github.com/user-attachments/assets/8c1427a0-fb7d-4e4e-9c48-c2474cb613b6" height="18" id="5">. **This indicates** that there is **an issue** with the corresponding component. **Details** about this issue will be displayed **when hovering over** the warning triangle:

 _**For Channels**_<br/>
It is possible that a function is used, but the **code template library** that the function belongs to **is not referenced by the channel**:<br/>
<img src="https://github.com/user-attachments/assets/8e56b30d-ae15-46cc-a231-178ec6877a3b" height="80">


It is further possible that a **channel uses a function that is not defined** at all:<br/>
<img src="https://github.com/user-attachments/assets/f96049e8-a481-458a-96c9-10f39e7115fe" height="100">


 _**For Code Templates**_<br/>
It is possible that **a function was defined multiple times** in the same code template and/or in different code templates. As overloading like in Java does not work in JavaScript, this might result in adverse events:<br/>
<img src="https://github.com/user-attachments/assets/209ced85-ff46-47b2-aabb-e5ff6dcab981" height="90">

<h2>Select Components</h2>
A component can be selected by clicking on a row of the table representing a Mirth instance. When a component is clicked it is highlighted in yellow.
<h3>Corresponding Component in other Mirth Instance</h3>
If a second Mirth instance is shown and the selected component also exists on the other instance, it is highlighted in orange
<h3>Multi-Select</h3>
It is possible to select multiple components at once by using the usual multi-select keys <b>&lt;ALT&gt;</b>, respectively <b>&lt;SHIFT&gt;</b> when clicking on components.
<h3>Key Navigation</h3>
The <b>&lt;UP&gt;</b> and <b>&lt;DOWN&gt;</b> arrow-keys can be used to navigate between the components of a Mirth instance.<br/>
If 2 Mirth instances are shown and the selected component exists on both Mirth instances, the <b>&lt;LEFT&gt;</b> and <b>&lt;RIGHT&gt;</b> arrow-keys can be used to navigate between the Mirth instances.

<h2>View Component Details</h2>
When a component is selected, its details are displayed below the Mirth instances. These details consist of attributes describing the component and the component's source code.

<h3>Component Attributes</h3>
What kind of Attributes are displayed partially depends on the selected component type (channels or code templates).
<h4>For Channels:</h4>

<h5>Description</h5>
In general, the use of HTML is possible (and encouraged) for all description elements. The HTML used in the JavaScript-Doc header of functions is also displayed in the Mirth Administrator.

The content displayed is the same as the Description field on the Mirth Administrator's Channel Summary tab (but with HTML enabled).<br/>
<img src="https://github.com/user-attachments/assets/7c517874-7e41-43d5-ad99-84ca4ec6728f" height="270" id="descriptionChannel"><br/>

<h4>For functions and code templates:</h4>
<h5>Function Name</h5>
The name of the function followed by brackets. This attribute is only available for functions (not for code templates)<br/>
<i><b>Example:</b> yourFunction()</i>
<h5>Template Name</h5>
The name of the code template. In case of a function its the name of the code template containing the function
<h5>Type</h5>
Always <b>Code Template</b>
<h5>Description</h5>

For each function definition found in a code template, a JavaScript-Doc header can be used and will be interpreted as it's description. Even code templates without a function can have a JavaScript-Doc header at the top.<br/>
<img src="https://github.com/user-attachments/assets/efdd6e1a-8c2f-42d0-beea-d1dce3a7b02a" height="270" id="descriptionCodeTemplate"><br/>
If a JavaScript-Doc header was found for the function or code template, the description may consist of up to 3 parts:
<ul><li><b>Description</b> <img src="https://github.com/user-attachments/assets/6f641cc5-519f-43aa-92a0-0b315a6e8c19" height="18" id="1"><br/>
What the function does in general</li>
<li><b>Parameters</b> <img src="https://github.com/user-attachments/assets/f466b0af-1f7b-407f-88bf-3fafab1714c2" height="18" id="2"><br/>
The description of each parameter of the function. Even if the function does not have a JavaScript-Doc header, its parameters are listed here.</li>
<li><b>Return value</b> <img src="https://github.com/user-attachments/assets/0d534137-9f2a-45a9-834a-f3a71ee8391d" height="18" id="3"><br/>
Specifies what a function returns when it is executed</li>
</ul>
<h5>Version</h5>
<h5>Last Change</h5>
<h5>Id</h5>
<h5>Referenced by channel</h5>
<h5>Referenced by function</h5>

<h4>Dependencies</h4>
<h3>Component Source Code</h3>
<h3></h3>
<h3></h3>
<h2>Compare Components</h2>
<h3>Meta Data</h3>
<h3>Source Code</h3>
<h3>Display Modes</h3>
<h2>Migrate Components</h2>
<h3>Select Components to Migrate</h3>
<h4>Single Components</h4>
<h4>Multiple Components</h4>
<h4>Component Groups</h4>
<h4>Automatically Migrate referenced Functions</h4>
<h3>Handle Migration Conflicts</h3>
<h4>Differing Mirth Versions</h4>
<h4>Component already exists on Target System</h4>
<h3>Migration Report</h3>
<h2>Refresh Content</h2>

<h1>More will follow soon...</h1>

