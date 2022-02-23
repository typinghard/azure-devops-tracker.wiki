## Requisites 
- SQL Server
- .Net Core 3.1+ Application
- Azure DevOps Account

## Installation and Configuration

### Package installation
```c#
PM > Install-Package AzureDevOpsTracker -Version 1.0.1
```

### Step 1 - Configuring the Startup.cs
Once the nuget is installed, update the **Startup.cs** [OWIN](https://docs.microsoft.com/en-us/aspnet/aspnet/overview/owin-and-katana/owin-startup-class-detection) file of your .net application with the code ahead:

```c#
public void ConfigureServices(IServiceCollection services)
{
    services.AddAzureDevopsStateTracker(new AzureDevopsStateTracker.Data.DataBaseConfig("[CONNECTION_STRING]"));
}

public void Configure(IApplicationBuilder app, IServiceProvider serviceProvider)
{
    app.UseAzureDevopsStateTracker(serviceProvider);
}
```

### Step 2 - Creating the Controller
For the Azure DevOps Service Hook Integration, it is necessary that your application has/have two EndPoints to receive a POST HTTP Request with a specific Json. These endpoints will receive Workitems data when it is created or updated.

```c#
public class ExampleController : Controller
{
    private readonly IAzureDevopsTrackerService _azureDevopsTrackerService;

    public ExampleController(
        IAzureDevopsTrackerService azureDevopsTrackerService)
    {
        _azureDevopsTrackerService = azureDevopsTrackerService;
    }

    [HttpPost("workitem-updated")]
    public async Task<IActionResult> WorkItemUpdated([FromBody] UpdatedWorkItemDTO updatedWorkItemDTO)
    {
        await _azureDevopsTrackerService.Update(updatedWorkItemDTO);
        return Ok();
    }

    [HttpPost("workitem-created")]
    public async Task<IActionResult> WorkItemCreated([FromBody] CreateWorkItemDTO createWorkItemDTO)
    {
        await _azureDevopsTrackerService.Create(createWorkItemDTO);
        return Ok();
    }

    [AllowAnonymous]
    [HttpGet("release-changelog")]
    public IActionResult ReleaseChangelog()
    {
        var changeLog = _changeLogService.Release();
        if (changeLog is null) return new OkObjectResult("There's no WorkItems waiting for a ChangeLog");
           var message = _changeLogService.SendToMessengers(changeLog);
        return new OkObjectResult(message);
    }

    [AllowAnonymous]
    [HttpGet("count-items-for-release")]
    public IActionResult CountItemsForRelease()
    {
       try
       {
            var count = _changeLogService.CountItemsForRelease();
            var returnText = new StringBuilder();
            if (count == 0 || count == 1)
                returnText.Append($"{count} Item");
            else
                returnText.Append($"{count} Items");

            return new OkObjectResult(new { data = returnText.ToString() });
        }
        catch (Exception ex)
        {
            return new OkObjectResult(new { data = ex.Message });
        }
    }
}
```
_For more informations and an example about the Azure DevOps Tracker in a **Azure Function**, visit our repository [Azure DevOps Function Tracker](https://github.com/typinghard/azure-devops-tracker-function)._

## Configuring the Azure DevOps

### Creating the subscription
![Step1](https://drive.google.com/uc?export=view&id=1RaNZunGk5eECqJvXeltEPkFckmDLnemG)

### Configuring the service
![Step2](https://drive.google.com/uc?export=view&id=1OXIK9uHuIezhNn_lP1Yc7N7R3C1970__)
![Step3](https://drive.google.com/uc?export=view&id=1RlT9fXCiqLZXgqETZvegPYZ3Csy8dLLt)
![Step4](https://drive.google.com/uc?export=view&id=1GD-WziU_dL0QCz9paxVCP-UhTnjAhy_t)

The same steps has to be done to “WorkItem Updated”.

## Configuring the ChangeLog
In Azure Devops Process Configuration Page is possible to edit the WorkItem fields.
To the ChangeLog be functional, it is necessary that one field called exactly by "ChangeLog Description" be created.
![Step5](https://drive.google.com/uc?export=view&id=1oD_Pzp3OFoSfAIYvLArDLooCEJGp2Vtj)

When some WorkItem status change to _Closed_ and there is some text in _ChangeLog Description_ field, this WorkItem will be waiting for a ChangeLog.
It's possible to know how many items are waiting for a ChangeLog through the method `IChangeLogService.CountItemsForRelease()`.

In the Controller example above, the Action `count-items-for-release` has this responsability.

To release a ChangeLog, the method `IChangeLogService.Release()` must be called and, if you want to publish then in some Messenger we have support, the method `IChangeLogService.SendToMessengers(changeLog)` need to be called.

In the Controller example above, the Action `release-changelog` has this responsability.

To make it easier to use ChangeLog, we recomend to use the site https://shields.io/ to create a button that display the number of items waiting for ChangeLog and when we click it the ChangeLog is released and published.

Shields.io Button example:
`[![Button](https://img.shields.io/badge/dynamic/json?color=%237bd1d7&style=for-the-badge&label=RELEASE%20CHANGELOG&query=%24.data&url=[URL DA SUA API]/count-items-for-release)]([URL DA SUA API]/release-changelog)`

The result:
![image](https://user-images.githubusercontent.com/8580675/153727295-5c9b49f5-bdeb-4376-82ef-b9a52d608b1d.png)

To the correct use of ChangeLog in Microsoft TEams and Discord, a Wbhook needs to be created.
For more informations about how to create a webhook, access:

Discord: https://support.discord.com/hc/en-us/articles/228383668-Usando-Webhooks

Microsoft Teams: https://docs.microsoft.com/en-us/microsoftteams/platform/webhooks-and-connectors/how-to/add-incoming-webhook

Microsoft Teams ChangeLog message example:
![image](https://user-images.githubusercontent.com/8580675/153727579-183c5ec2-f36d-4b1c-90eb-4a7d3b7d85ca.png)

That’s it! Now all changes made to WorkItems will be automatically saved in the database and your team will have an automatic ChangeLog!! 🎉😍

# Examples
### Time by State in a Sprint:
```sql 
select 
	t.State, 
	dbo.ToTime(AVG(t.TotalWorkedTime)) as AvgTime,
	dbo.ToTime(MAX(t.TotalWorkedTime)) as MaxTime,
	dbo.ToTime(MIN(t.TotalWorkedTime)) as MinorTime,
	dbo.ToTime(SUM(t.TotalWorkedTime)) as SumTime,
	AVG(t.TotalWorkedTime / 60 / 60) as AvgInHours
from WorkItems w
join TimeByStates t on t.WorkItemId = w.Id
where 1=1 
and w.IterationPath = 'Sprint 12'
and w.Type IN ('Bug', 'Task')
group by t.State
```
### Longest Tasks and Bugs by time at Active State in a Sprint:
```sql
select 
	w.Id, 
	w.Title,
	dbo.ToTime(t.TotalWorkedTime) as TotalWorkedTime, 
	w.AssignedTo,
	t.TotalWorkedTime
from WorkItems w
join TimeByStates t on t.WorkItemId = w.Id
where w.IterationPath = 'Sprint 12'
and w.Type IN ('Bug', 'Task')
and t.TotalWorkedTime > 60
and t.State = 'Active'
order by t.TotalWorkedTime desc
```

### Live Demo
We have a DataBase with a public user to help you test the Azure DevOps Tracker in fully working!

- Server: tcp:sql-azure-devops-tracker.database.windows.net,1433
- Database: sqldb-azure-devops-tracker
- User: public_user
- Password: @Adt123456_

Azure DevOps project link that is connected to this database:
[Azure Devops - TypingHard](https://dev.azure.com/TypingHard/Typing%20Hard%20Project)

## Work in Progress
[![Board Status](https://dev.azure.com/TypingHard/d4c93848-a1a0-443d-acf6-db9e9db5d3d0/c4b92646-72a0-4fde-8ed9-0fcf56a75a96/_apis/work/boardbadge/2a7b96e9-0246-4ad4-a632-927f4f6c0ca0?columnOptions=1)](https://dev.azure.com/TypingHard/d4c93848-a1a0-443d-acf6-db9e9db5d3d0/_boards/board/t/c4b92646-72a0-4fde-8ed9-0fcf56a75a96/Microsoft.RequirementCategory/)

 - [Pack 1](https://dev.azure.com/TypingHard/Typing%20Hard%20Project/_boards/board/t/Typing%20Hard%20Project%20Team/Stories/?workitem=33)
 - [Pack 2](https://dev.azure.com/TypingHard/Typing%20Hard%20Project/_boards/board/t/Typing%20Hard%20Project%20Team/Stories/?workitem=45)
 - [Pack 3](https://dev.azure.com/TypingHard/Typing%20Hard%20Project/_boards/board/t/Typing%20Hard%20Project%20Team/Stories/?workitem=46)
