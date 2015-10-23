CLIFramework comes with a powerful table generator out of the box, which is inspired by Symfony/Console component.

Beyond the features that symfony/console already provided, the CLIFramework table generator can help you customize the table cell styling, for example, cell alignment, handling text overflow, background color, foreground color and text format... etc

Features are listed below:

- Cell alignment.
- Column alignment.
- Cell foreground customization.
- Cell background customization.
- Text overflow handling: `ellipsis`, `clip`, `wrap`
- Cell formatters:
  - CurrencyFormatCell
  - DateFormatCell
  - DurationFormatCell
  - NumberFormatCell
  - PercentFormatCell
  - SpellOutNumberFormatCell
- Table styles:
  - TableStyle
  - BorderlessTableStyle
  - CompactTableStyle
  - MarkdownTableStyle


Example
-------------
Here is the minimal example:

```php
use CLIFramework\Component\Table\Table;

$table = new Table;
$table->setHeaders([ 'Published Date', 'Title', 'Description' ]);
$table->addRow(array( 
    "September 16, 2014",
    "Zero to One: Notes on Startups, or How to Build the Future",
    "If you want to build a better future, you must believe in secrets.
    The great secret of our time is that there are still uncharted frontiers to explore and new inventions to create. In Zero to One, legendary entrepreneur and investor Peter Thiel shows how we can find singular ways to create those new things. ",
    29.5
));
$table->addRow(array( 
    "November 4, 2014",
    "Hooked: How to Build Habit-Forming Products",
    ["Why do some products capture widespread attention while others flop? What makes us engage with certain products out of sheer habit? Is there a pattern underlying how technologies hook us? "
    , "Nir Eyal answers these questions (and many more) by explaining the Hook Model—a four-step process embedded into the products of many successful companies to subtly encourage customer behavior. Through consecutive “hook cycles,” these products reach their ultimate goal of bringing users back again and again without depending on costly advertising or aggressive messaging."],
    99,
));
echo $table->render();
```

And which outputs:

```
+--------------------+-------------------------------------------------+----------------------------------------------------+------+
| Published Date     | Title                                           | Description                                        |      |
+--------------------+-------------------------------------------------+----------------------------------------------------+------+
| September 16, 2014 | Zero to One: Notes on Startups, or How to Build | If you want to build a better future, you must     | 29.5 |
|                    | the Future                                      | believe in secrets.                                |      |
|                    |                                                 | The great secret of our time is that there are     |      |
|                    |                                                 | still uncharted frontiers to explore and new       |      |
|                    |                                                 | inventions to create. In Zero to One, legendary    |      |
|                    |                                                 | entrepreneur and investor Peter Thiel shows how we |      |
|                    |                                                 | can find singular ways to create those new things. |      |
|                    |                                                 |                                                    |      |
| November 4, 2014   | Hooked: How to Build Habit-Forming Products     | Why do some products capture widespread attention  | 99   |
|                    |                                                 | while others flop? What makes us engage with       |      |
|                    |                                                 | certain products out of sheer habit? Is there a    |      |
|                    |                                                 | pattern underlying how technologies hook us?       |      |
|                    |                                                 |                                                    |      |
|                    |                                                 | Nir Eyal answers these questions (and many more)   |      |
|                    |                                                 | by explaining the Hook Model—a four-step process   |      |
|                    |                                                 | embedded into the products of many successful      |      |
|                    |                                                 | companies to subtly encourage customer behavior.   |      |
|                    |                                                 | Through consecutive “hook cycles,” these           |      |
|                    |                                                 | products reach their ultimate goal of bringing     |      |
|                    |                                                 | users back again and again without depending on    |      |
|                    |                                                 | costly advertising or aggressive messaging.        |      |
+--------------------+-------------------------------------------------+----------------------------------------------------+------+
```

Setting Up Style
----------------
There are 3 built-in table styles which you can directly use:

  - TableStyle
  - BorderlessTableStyle
  - CompactTableStyle
  - MarkdownTableStyle

To use an existing style, you can simply do:

```php
use CLIFramework\Component\Table\BorderlessTableStyle;
$table->setStyle(new BorderlessTableStyle);
```

Adding New Rows
---------------
As you've already seen above, you can add new rows by the `addRow` method:

```php
$table->addRow([ 'Column 1', 'Column 2', 'Column 3'  ]);
```

To combine multiple-line into one single column, you can add a newline character between the lines or use an array to separate:

```php
$table->addRow([ 'Column 1', 'Column 2', ['Column 3', 'Extra Line']  ]);
```

Note that `addRow` method can take an array of string or a `CLIFramework\Component\Table\RowSeparator` object. You can generate a row separator by the following statement:

```php
$table->addRow(new RowSeparator);
```

Customizing Cell
----------------
You might want to customize specific cell in some cases. To customize a specific cell, you can use `CellAttribute` object to annotate the styles of a cell:

```php
$attrs = new CellAttribute;
$attrs->setBackgroundColor('blue');
$attrs->setForegroundColor('red');

// Put the attribute object inside an array of cell strings
$table->addRow([
   [$attrs, 'Column 1'],
   'Column 2',
   ['Column 3', 'Extra Line']  ]);
```

You can also use the cell attribute object to specify the alignment of a cell:

```php
$attrs->setAlignment(CellAttribute::ALIGN_RIGHT);
$attrs->setAlignment(CellAttribute::ALIGN_CENTER);
```

Or set the text overflow behaviour:

```php
$attrs->setTextOverflow(CellAttribute::ELLIPSIS);
$attrs->setTextOverflow(CellAttribute::WRAP);
$attrs->setTextOverflow(CellAttribute::CLIP);
```
