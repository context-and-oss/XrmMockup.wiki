Scenario
---
A member of a owner team should be able to create, read, update any records that the team it self has privilege to.

Creating The Test
---
The following test ensures that the specification is met. Note that the TypeDeclarations.cs file should be included in the solution and the namespace XrmMockup.TypeDeclarations should be referenced.

```csharp
[TestInitialize]
public void Initialize()
{
    EntityReference businessUnitId = crm.RootBusinessUnit;
    businessUnit1 = new BusinessUnit { ParentBusinessUnitId = businessUnitId, Name = "Business Unit 1" };
    businessUnit1.Id = orgAdminService.Create(businessUnit1);

    // SystemCustomizer - read account - user level, write account - user level
    team = new Team { Name = "Team", BusinessUnitId = businessUnit1.ToEntityReference(), TeamType = Team_TeamType.Owner };
    team = crm.CreateTeam(orgAdminService, team, SecurityRoles.SystemCustomizer).ToEntity<Team>();

    user = crm.CreateUser(orgAdminService, businessUnit2.ToEntityReference(), SecurityRoles.SystemCustomizer) as SystemUser;

    parentAccount = new EntityReference(Account.EntityLogicalName, orgAdminService.Create(new Account { Name = "Parent Account" }));
    account = new EntityReference(Account.EntityLogicalName, orgGodService.Create(new Account { Name = "Child Account", ParentAccountId = parentAccount, OwnerId = team.ToEntityReference() }));
}

[TestMethod]
public void TeamAccessTest()
{
    Assert.IsFalse(CanRead(user, account));

    crm.AddUsersToTeam(team.ToEntityReference(), user.ToEntityReference());
    Assert.IsTrue(CanRead(user, account));

    crm.RemoveUsersFromTeam(team.ToEntityReference(), user.ToEntityReference());
    Assert.IsFalse(CanRead(user, account));
}

public bool CanRead(SystemUser user, EntityReference account)
{
    try
    {
        var entity = Account.Retrieve(crm.CreateOrganizationService(user.Id), account.Id);
        return entity != null;
    }
    catch (FaultException e)
    {
        return false;
    }
}
```