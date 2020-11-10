[[_TOC_]]
# Overview

The `Matrix` module provides is an inference-based rules engine which provides weighted recommendations.

# Home Page

The `Matrix` Home Page works in accordance with [Home Pages](/quandis/Configuration-Guide/wiki/Rules-Administrator#home-pages).

# Summary Page

The `Matrix` Summary Pages work in accordance with [Summary Pages](/quandis/Configuration-Guide/wiki/Rules-Administrator#summary-pages).

| Custom Option | Description |
| - | - |
| Copy | Copy the `Matrix` template to a new template. |
| What-if Analysis | Test a `Matrix` lookup be entering inputs.  |
| Create a Score | Create a [Score Template](/quandis/Configuration-Guide/wiki/Template-Administrator/Scoring), that uses the [MatrixEngine](/quandis/Configuration-Guide/wiki/Template-Administrator/Scoring/MatrixEngine), with the same name as the `Matrix` and `Items` for each of the `Outputs`. |

| Configuration Panel | Description |
| - | - |
| [Matrix View](#Matrix-View) | The `Matrix View` panel works in accordance with [Search Results](/quandis/Configuration-Guide/wiki/Rules-Administrator#search-results) and allows for configuring the rules of the `Matrix`. |

## Matrix View

The `Matrix View` panel works in accordance with [Search Results](/quandis/Configuration-Guide/wiki/Rules-Administrator#search-results) and allows for configuring the rules of the `Matrix`.

| Custom Option | Description |
| - | - |
| Edit Matrix | Update the properties of the `Matrix`. |
| Add Input Column | Add a new [Input](#Adding-an-Input) column to the `Matrix`. |
| Add Output Column | Add a new [Output](#Adding-an-Output) column to the `Matrix`. |
| Add Single Row | Add a new [Rule](#Adding-a-Rule) to the `Matrix`. |
| Copy Row | Add a copy of the [Rule](#Adding-a-Rule) to the `Matrix`. |

> Note: Test the rules by using the text boxes for each input within the `Matrix View` and clicking the search button to evaluate.

### Adding an Input

An input is used by the `Matrix` to determine the best output(s).

- **Dimension** is the name of the parameter, or module property, which is passed in when evaluating a `Matrix`
- **Value Type** is the type of the Input value
- **Weight** is a weight applied to the Input when evaluating a `Matrix`
- **XPath** is the path to the XML node when an XML document is being evaluated by the `Matrix`

> Note: Edit an Input header or value by clicking the `Edit` icon next to the text in the cell.

### Adding an Output

An output is returned when the `Matrix` evaluates the input(s).

- **Output Name** is the name of the Output value
- **Output Type** is the type of the Output value
- **Output Value** is the default value for the Output

> Note: Edit an Output header or value by clicking the `Edit` icon next to the text in the cell.

### Adding a Rule

A rule is a combination of inputs and outputs that represent a business rule.

- **Matches** an enumerated lists
  - e.g. create a single rule that matches multiple items: Category in “DB Analysis, Training”
- **Does not match** an enumerated list
  - e.g. create a single rule that does not match some investors: Category not in “DB Analysis, Training”
- **Weighted best match** resolves conflicting rules easily by weight
  - e.g. Amount is $130 if the client is Acme, $250 if the category is Rule Writing, and if Acme orders Rule Writing, the Acme pricing wins (because the Client is weighted more heavily than the category)

> Note: % can be used within the text to represent a wild card of anything that comes before, within, or after other text.
