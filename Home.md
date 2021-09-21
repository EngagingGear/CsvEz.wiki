# CSV EZ – A library for loading and saving CSV files
A common problem in business applications is a desire to save and load data from the application in the form of a CSV file for use in applications like Excel. This library provides a simple mechanism to do this.

## Basic Usage
To use you must first install the package:
```
Install-Package CsvEz
```

Below is some code that shows typical usage.

```
using System;
using System.Collections.Generic;
using System.IO;
using System.Linq;
using CsvEzNs;

namespace CSVSample
{
    class Program
    {
        static void Main(string[] args)
        {
            // Configure the file mapping
            var csv = new CsvEz<Sample>(() => new Sample())
                .Column("User Id", "id")
                .Column("User's Name", "name")
                .Column("Date", "when", "MM/dd/yyyy")
                .Column("Time",
                    (s, v) =>
                        {
                            var t = DateTime.Parse(v);
                            s.when += new TimeSpan(0, t.Hour, t.Minute, t.Second);
                        },
                    (s) => s.when.ToString("hh:mm:ss"))
                ;

            // Get data and export it
            var data = GetSampleData();
            var exportedLines = csv.Export(data);
            Console.WriteLine($"The export file looks like this:");
            Console.WriteLine(string.Join(Environment.NewLine, exportedLines));
            File.WriteAllLines("sample.csv", exportedLines);
            if (csv.Errors.Any())
            {
                Console.WriteLine($"Export errors:);");
                Console.WriteLine($"{string.Join(Environment.NewLine, csv.Errors)}");
            }

            // Now import that same data
            var importedLines = File.ReadAllLines("sample.csv");
            var reread = csv.Import(importedLines);
            if (csv.Errors.Any())
            {
                Console.WriteLine($"Import errors:);");
                Console.WriteLine($"{string.Join(Environment.NewLine, csv.Errors)}");
            }
        }

        private static List<Sample> GetSampleData()
        {
            return new List<Sample>()
            {
                new() {id = 1, name = "John", when = new DateTime(2001, 1, 1, 1, 2, 3)},
                new() {id = 2, name = "Mary", when = new DateTime(2002, 2, 2, 1, 2, 3)},
                new() {id = 3, name = "Tom", when = new DateTime(2003, 3, 3, 1, 2, 3)}
            };
        }

        class Sample
        {
            public int id;
            public string name;
            public DateTime when;
        }
    }
}
```
The first part of the code defines the columns in the file:
```
            var csv = new CsvEz<Sample>(() => new Sample())
                .Column("User Id", "id")
                .Column("User's Name", "name")
                .Column("Date", "when", "MM/dd/yyyy")
```

Here we use fluid calls, to add three columns: the first parameter is the name of the column (as given in the first row of the file) and the second is the name of the property in the sample data file. Most basic types (string, int, Date etc.) are supported here.

In the last Column call you will see there is a third parameter. This is the formatting to use for the data item in that column. If omitted then default formatting is used.
We also have a fourth column:
```
                .Column("Time",
                    (s, v) =>
                        {
                            var t = DateTime.Parse(v);
                            s.when += new TimeSpan(0, t.Hour, t.Minute, t.Second);
                        },
                    (s) => s.when.ToString("hh:mm:ss"))
```

In this case we have user defined actions to import and export this field. The first one takes two parameters, s – the object we are importing into, and v, the string value to import.

You will see in this case we parse the value as a DateTime, then we add the hour/minute/second for this to the existing date. We imported the date in this column call that we already looked at:
```
                .Column("Date", "when", "MM/dd/yyyy")
```

So the date is set, now we add back in the time. With this we can have the when column split as a date and a time in separate columns. Also notice that the columns are always evaluated in order, so when we get to the Time column we can rely on the date column already having been evaluated.

One important point – the type for the data (Sample in our case) must be a reference type (a class as opposed to a struct.) This is necessary to save complications here. An Action cannot take a ref parameter, so rather than introducing a delegate, we place this restruction so that it is easier to use in the most common case.
```
            var data = GetSampleData();
            var exportedLines = csv.Export(data);
```

Here we get some sample data – this is where the application would supply the data to be exported. Then we call Export, which returns a list of lines of the file.
```
            if (csv.Errors.Any())
            {
                Console.WriteLine($"Export errors:);");
                Console.WriteLine($"{string.Join(Environment.NewLine, csv.Errors)}");
            }
```

When evaluating data for output, we capture any conversion exceptions and store them in an array called Errors. Note we keep trying, so one erroneous line does not stop the rest of the export.

All errors start with the line number and a colon followed by the column’s name, followed by the exception message:

`23: Last Login: Date cannot be null`

Here we see an exception of “Date Cannot be null” when converting the “Last Login” column on line 23.

Now, as a sample, we import the same values:
```
            var importedLines = File.ReadAllLines("sample.csv");
            var reread = csv.Import(importedLines);
            if (csv.Errors.Any())
            {
                Console.WriteLine($"Import errors:);");
                Console.WriteLine($"{string.Join(Environment.NewLine, csv.Errors)}");
            }
```

This should be self-evident, however, one detail: when we created the CsvEz object we had a parameter to create an object:
```
            var csv = new CsvEz<Sample>(() => new Sample())
```

So, to import lines we must create and object, which we can then set the fields for.

If you are exporting only, you can omit this, however, if you try to import without a create object parameter in the constructor it will throw an exception.

On this subject, it is perfectly valid to create an object to import only or export only. The only difference is when you are specifying a lambda import column. You may leave either blank.

## Options
There are a few options to control the output:
•	SplitChar(c) – by default “,” is used as the character to split columns, however, sometimes a different character is required, commonly a tab or pipe. You can set this by adding this function to the end of the new CsvEz() line.
*       SkipColumn(name) -- this indicates that the column should be skipped. The name is optional, however, if given the column header must match it.
•	ExcludeHeaders() – if added at the end of the new CsvEz() line it will indicate that export does not add a header line, and import does not expect one.
```
            var csv = new CsvEz<Sample>(() => new Sample())
                .Column("User Id", "id")
                .Column("User's Name", "name")
                .Column("Date", "when", "MM/dd/yyyy")
                .SplitChar(‘\t’)
                .ExcludeHeaders();

Will apply these options to our original example.
