Quandis' flagship product, Quandis Business Objects (QBO), offers a tool set to enable small engineering teams to build high performance, high priority platforms quickly, at the lowest possible cost, using the best engineering principles available.

## Small Teams

When Quandis engages in a project, we target teams of 3 people: a business analyst, a developer, and a software architect (who is typically a part-time participant). 
- The business analyst is responsible for configuring QBO to implement the project. 
- The developer writes plugins when the BA encounters use cases that the analyst cannot configured with QBO
- The architect is consulting to ensure the proper QBO components are being used, and to extend the core platform as new patterns arise.

It is our preference that our teams work with a matching client team, to effectively teach QBO. Reading [documentation](https://github.com/quandis/qbo3-documentation/wiki) is fine, but actually building a solution is a far richer way to learn.

## Requirements constantly change

When developing requirements, the trick is to identify the parameters that are likely to change constantly, and engineering the solution anticipating that. For example, take the following requirement:

> "Given all of our loans, based on a combination of loan amount, state, and county, determine if an appraisal is required, select an appraisal management vendor, place the order via an API call with the vendor. We are using 4 appraisal management vendors, and should round-robin assignment."

### Subtlety 1: Appraisal determination

The requirements indicate the need for an appraisal is determine from loan amount, state, and county. Assume this will change, with additional metrics introduced on a rolling basis. Select a rules engine that can accept all loan metrics and return whether an appraisal is required or not. Have the business unit own maintenance of the rule.

### Subtlety 2: Vendor selection

Round-robin assignment sounds nice. Assume however this too will change. Perhaps some vendors are better in the Northeast than the South. Apply the rules engine selected for appraisal determination to this use case as well, but keep in mind it's a different rule, possibly maintained by a different business unit!

### Subtlety 3: Vendor APIs

Okay, this is traditional coding (no rules engine). Use good [micro-service](https://martinfowler.com/articles/microservices.html) [design strategies](https://stackoverflow.com/questions/29117570/orchestrating-microservices) here. We suggest:

- The service accept a singleton or a stream of orders
- Future projects may use the API: parameters instead of hard coded values!
- Difficult coding choices are [feature toggle](https://www.martinfowler.com/articles/feature-toggles.html)

> Hey developers: whenever you ask a client if they want to do X or Y, stop. Can you reasonably code to handle both X and Y, and parameter-drive or feature toggle the choice? If so, you've just added value!

When a vendor API is complete, anyone in the company (with permissions) should be able to call it, not just the workflow being designed for this requirement.

To quote a client:

> "We know six-sigma. We're excellent at requirements gathering. We handed a project to IT, and 6 months later got **exactly** what we asked for. Only then did we realize business unit **requirements had changed** during those 6 months."

## Code, Low-code, and No-code

Everyone wants a no-code solution. That's rarely realistic. The sweet spot is using no-code where it shines, low-code to tweak around the edges, and code what's really unique.

The ugly secret to no/low-code solutions: every one includes hooks for adding code. 

|Platform|Languages|
|-|-|
|QBO|[C#](https://docs.microsoft.com/en-us/dotnet/csharp/tour-of-csharp/), [SQL](https://docs.microsoft.com/en-us/sql/t-sql/language-reference?view=sql-server-ver15)|
|Salesforce|[Apex](https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_intro_what_is_apex.htm), [SOQL](https://developer.salesforce.com/docs/atlas.en-us.soql_sosl.meta/soql_sosl/)|
|Pega|[Java - sort of](https://community.pega.com/sites/default/files/help_v63sp1/Content/concepts/concepts2/howsystemrulesetlist.htm)|
|Mendix|[Java](https://docs.microsoft.com/en-us/sql/t-sql/language-reference?view=sql-server-ver15)|


## References:

- [Small Teams Focused on Delivering Outcomes Produce the Best Results](https://devops.com/small-teams-focused-on-delivering-outcomes-produce-the-best-results/)
- [No Code VS Low Code. What’s the Difference? It. Doesn't. Matter.](https://www.freecodecamp.org/news/no-code-vs-low-code-defined/)
