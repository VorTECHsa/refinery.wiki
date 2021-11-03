# Basic extraction features

All examples are located within the spreadsheet called `basic_examples.xlsx`

## Simple table

We will start with the most simple case located in `simple` spreadsheet — the way Excel spreadsheets should be actually used.
There is only a single table here that needs to be parsed, so let's do that!
You can 

The whole workbook definition looks like that
```kotlin
val definition = WorkbookParserDefinition(
            spreadsheetParserDefinitions = listOf(
                SheetParserDefinition(
                    sheetNameFilter = { it == "simple spreadsheet" },
                    tableDefinitions = listOf(
                        TableParserDefinition(
                            requiredColumns = setOf(
                                HeaderCell("team"),
                                HeaderCell("plays"),
                                HeaderCell("wins"),
                                HeaderCell("goal diff"),
                                HeaderCell("points"),
                                HeaderCell("date")
                            )
                        )
                    )
                )
            )
        )
```

Let's tackle this big chunk of code object-by-object now!

`WorkbookParserDefinition` is the entrypoint of all defintions. The most important thing to know for now is that it contains a list of spreadsheet definition. And each spreadsheet parser definition contains a list of table parser defitions.

As we have multiple spreadsheets within a workbook, we applied `sheetNameFilter` to only parse a spreadsheet we needed. This is a lambda function that is simply checked against the name of the spreadsheet.

The most interesting part for us here is `TableDefinition`

```kotlin
TableParserDefinition(
    requiredColumns = setOf(
        HeaderCell("team"),
        HeaderCell("plays"),
        HeaderCell("wins"),
        HeaderCell("goal diff"),
        HeaderCell("points"),
        HeaderCell("date")
    )
)
```

This way you define the header row so that `refinery` can locate it and further resolve the table location (start row, header row, end row).

Then we will use supply the `WorkbookParser` with definition and workbook and invode `parse` method to get the list of parsed records back.
```kotlin
val workbook = WorkbookFactory.create(file)
val parsedRecords = WorkbookParser(definition, workbook).parse()
```

By default, all parsed records will be of type `GenericRecord` which has a `Map<String, Any>` data holder inside
In our case we got 4 records back, and in the assertion block you can see how they look like

