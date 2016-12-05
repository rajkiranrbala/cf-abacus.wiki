# Understanding reports in abacus

One of the frequently asked question by people who start using abacus is about getting reports and understanding them. Hence I decided to write this article that might make things easier for you.


## The API

Abacus provides apis to read the aggregated data for the organizations. The api is defined in the abacus-usage-reporting web app and is accessible using the following endpoints

```
GET http://localhost:9088/v1/metering/organizations/:organization_id/aggregated/usage
GET http://localhost:9088/v1/metering/organizations/:organization_id/aggregated/usage/:time
```

The api needs an `organization_id` and an optional `time` parameter. If `time` is not provided, it defaults to the current time. Reports from abacus are point in time reports, usage that were aggregated until time `t`. A common misconception is to think that if `t` falls in a month, then the report is for that corresponding month. At the end of the article you must be able to 

## Report Structure

The abacus report is quite huge and hence I am breaking down the reports into smaller chunks so that it would be a bit easier for me to explain.

I have the the javascript object properties found in the report and their purpose in the comment before the property.

### Top Level

```javascript
{
  organization_id: 'region:org'
  // Charges at org level
  windows: [...],
  // Resources used in the org
  resources: [...],
  // Spaces in the organization
  spaces: [{
    space_id: 'space',    
    // Charges at space level
    windows: [...],
    // Resource used in the space
    resources: [...],
    // Consumers in the space
    consumers: [{
      consumer_id: 'consumer',
      // Charges at consumer level
      windows: [...],
      // Resource used in the consumer
      resources: [...]
    },...]
  },...]
}
```

### The Resource

The objects in the `resources` array looks like this

```javascript
{
  resource_id: 'resource',    
  // Aggregated quantities for the resource
  aggregated_usage: [...],
  // Charges for the resource
  windows: [...],
  // Plans under the resource
  plans: [{      
    // The plan id is a combination of provisioning plan, metering, plan, rating plan and the pricing plan ids.
    plan_id: 'plan/mplan/rplan/pplan',
    // Aggregated quantities for the plan
    aggregated_usage: [...]
    // Charges for the plan
    windows: [...]
  },...]
}
```

### Aggregated Usage
The objects in the `aggregated_usage` are for the metrics in the resource. The object looks like

```javascript
{  
  metric: 'metricname',
  // Aggregated quantities and charges for the metric
  windows: [...]
}
```

### Time Windows
 
This is the most tricky part of the report. Abacus aggregates usage at different granularities (second, minute, hour, day and month). The `windows` property is the time window and it is a two dimensional array. The outer dimension corresponds to the granularity and the inner dimensions says the actual time for which the usage occurred. The time windows are the ones that will help us create reports for usage consumed for a particular month or day.

In order to explain this better I need to bring up an other configuration parameter called `SLACK`. Slack is the duration of time within which the service provider should submit usage for a resource consumed. For example setting the `SLACK` to `5D` requires the service provider to submit  usage within 5 days after it actually occurred. If the `endtime` of the submitted usage is submitted after the slack then its rejected.

The `SLACK` parameter determines the size of the inner dimensions. I am gonna consider Abacus running with a SLACK of `5D`. If a usage that occurred on November 30 was submitted on December 2nd then the window structure looks like this.


|            | 0         | 1         | 2          |
|-----------:|-----------|-----------|------------|
| 0 (Second) |           |           |            |
| 1 (Minute) |           |           |            |
|   2 (Hour) |           |           |            |
| 3 (Day)    | 2016-12-2 | 2016-11-1 | 2016-11-30 |
| 4 (Month)  | 2016-12   | 2016-11   |            |

You can extrapolate the same of hour, minute and second windows. Its is important to know that, if you are aggregating by the second/minute/hour, you need to ensure that your SLACK window to be relatively small. If the service provider is submitting usage by the minute, then with a slack of 5 days, the maximum array size will of the minute window will be 7200.
