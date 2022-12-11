This user's guide will help you install the software and get to grips with the application.


## Requirements

- Python (at least v3.10.7)
- matplotlib (at least v3.6.0)
- forex_python (at least v1.8)
- Pillow (at least v9.3.0)

To install the dependencies, you can use *pip*

```bash
> pip install <dependency_name>
```

## Implemented features

1) Read and use a file in GIFT format
```bash
$ viewinfo <fileName>
```

2) Browse files from a file bank and view their contents in the console
```bash
$ list
$ open <fileName>
```

3) Select questions to build an exam, generated in GIFT format
```bash
$ createtest <userName> <testName> <questionsId...>
```

4) Verify the quality of test data prepared by a teacher
```bash
$ verify <testName>
```

5) Simulate the realization of an exam by a student with the generation of a report of the answers
```bash
$ passtest <testName>
```

6) Generate a file in VCard format with the personal and contact information of a teacher
```bash
$ createid
```

7) Visualize with a histogram the different types of questions included either in an exam or in a question bank
```bash
$ barchart <bankType> <fileName>

<bankType> : questions OR subjects
```

8) Compare a histogram with one or more histograms generated with files from the national question bank
```bash
$ cmpbarchart <bankType1> <fileName1> <bankType2> <fileName2>
```


## Report a bug

If you want to report a bug, you can create a ticket by [clicking here](https://git.utt.fr/philipp5/gl02_ace/-/issues/new?issue%5Bmilestone_id%5D=). <br>
> NB: Please make sure that the title of your ticket is clear so we do understand the bug. You can add a screenshot of the bug in the description if necessary. Don't forget to assign the label "Defect" to the ticket so we know that the problem is a bug.

</details>

You can also contact the development team directly by sending an email to one of the following addresses :

- agatha.basson@utt.fr
- elena.laosakoune@utt.fr
- corentin.philippe@utt.fr

> 💡 If you want to share an idea for improvement, you can also create a ticket with the label "Enhancement".