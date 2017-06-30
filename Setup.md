#1 Install from nuget
---------------------
There is a version of XrmMockup for each major version of Dynamics CRM, where the name is XrmMockup followed by the version, such as "XrmMockup2016". Install the one that matches your instance. 

#2 Configuring the MetadataGenerator
-------------------
The configuration file is located at your-test-project-folder/Metadata/MetadataGenerator/MetadataGenerator**.exe.config, where ** is your version of XrmMockup. 

The configuration file looks like the following. Replace the settings with your information.

```xml
<?xml version="1.0" encoding="utf-8" ?>
<configuration>
  <appSettings>
    <add key="url" value = "https://your.crm.instance.com/XRMServices/2011/Organization.svc" />
    <add key="username" value = "yourusername" />
    <add key="password" value = "yourpassword" />
    <add key="domain" value = "yourdomain" />
    <add key="authenticationprovider" value = "OnlineFederation" />
    <add key="entities" value = "account,contact" />
    <add key="solutions" value = "asolution,anothersolution" />
  </appSettings>
</configuration>
```

In order to use an entity inside a test, you need list it in the entities setting. Note that if you use XrmContext, or another early-bound generation tool, then all the entities used there will automatically be added to this list

#3 Build your project
---------------------
XrmMockup loads proxy types from your project's build paths, therefore be sure that the project has been build at least once.

#4 Generating metadata
----------------------
Run the generator executable located at your-test-project-folder/Metadata/MetadataGenerator/MetadataGenerator**.exe.

You should now notice that the metadata folder contains 2 new files, EntityMetadata.xml and TypeDeclarations.cs, as well as 2 new folders, SecurityRoles and Workflows.

The metadata only resembles the crm instance from when it was fetched, therefore the MetadataGenerator should be executed after each change in your crm instance, in order to test those changes.


#5 Defining a base test class
--------------------------
Now the metadata is setup and you're ready to test, but to make your life easier we present an example of a base test class, which all your test classes should extend, such that it becomes easier to write tests. After creating the base test class you're ready to write test.
```c#
using System;
using DG.Tools;
using Microsoft.Xrm.Sdk;
using Microsoft.VisualStudio.TestTools.UnitTesting;
using static DG.Tools.XrmMockupBase;

namespace DG.XrmMockupTest {

	[TestClass]
	public class UnitTestBase {
		private static DateTime _startTime { get; set; }

		protected IOrganizationService orgAdminUIService;
		protected IOrganizationService orgAdminService;
		protected static XrmMockup2016 crm;

		public UnitTestBase() {
			this.orgAdminUIService = crm.GetAdminService(new MockupServiceSettings(true, false, MockupServiceSettings.Role.UI));
			this.orgAdminService = crm.GetAdminService(); 
		}

		[TestCleanup]
		public void TestCleanup() {
			crm.ResetEnvironment();
		}


		[AssemblyInitialize]
		public static void InitializeServices(TestContext context) {
			InitializeMockup(context);
		}

		public static void InitializeMockup(TestContext context) {
			crm = XrmMockup2016.GetInstance(new XrmMockupSettings {
				BasePluginTypes = new Type[] { typeof(Plugin) },
				CodeActivityInstanceType = typeof(AccountWorkflowActivity),
				EnableProxyTypes = true,
				IncludeAllWorkflows = true
			});
		}
	}
} 
```
