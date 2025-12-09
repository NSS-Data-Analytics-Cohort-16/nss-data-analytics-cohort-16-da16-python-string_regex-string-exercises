## Pandas String Exercise

Real-world datasets rarely match perfectly; even simple fields like company names may contain typos, punctuation differences, inconsistent casing, or formatting issues. This exercise will help you practice the kinds of text cleaning steps that make merges and analysis possible.

In this exercise, you'll be working with a table of job postings and a second table containing company information.

Start by reading in the csv files into two DataFrames, one named job_postings and the other named companies.

### Cleaning Company Names

**Question 1:** How many values in the company column of job_postings do not appear in the company column of companies?

**Part 1:** Perform some initial cleaning on the company names. Save the results to a new column named company_clean.

Hints for this part: Check out the available [pandas string methods](https://pandas.pydata.org/docs/reference/series.html#string-handling).

1. Remove any non-alphabetic characters. Keep spaces, but replace other characters with a space. For example, "Acme-Corp" should become "Acme Corp". Hint: You may want to use regular expressions for this and the next part. Your best bet may be using a character class for this. See this [regular expressions cheat sheet](https://media.datacamp.com/legacy/image/upload/v1665049611/Marketing/Blog/Regular_Expressions_Cheat_Sheet.pdf).
2. Remove any extra spaces. For example, "NorthRiver   Tech" should be become "NorthRiver Tech". Hint: Use a regular expression to replace one or more consecutive whitespace characters with a single space. 
3. Remove any leading or trailing whitespace. Hint: There's a pandas method for this.
4. Title case all company names. Hint: There's a pandas method for this.

Reminder: you can chain multiple string methods together.

**Question:** How many of the cleaned company names that you created in Part 1 still don't appear in the company_clean column of the companies DataFrame?

**Part 2:**

One option to make it easier to merge is to ensure that capitalization is consistent between the two tables. To make merging easier, let’s standardize the case by converting both columns to lowercase.

Make a new column in the companies DataFrame named companies_merge which contains the company name all in lowercase.

Also, lowercase the company_clean column in job_postings.

**Question:** How many rows of job_postings still don't have a match in the companies table?

**Part 3:** It’s common to fix the last few merge mismatches manually, especially when they’re known typos or naming conventions.

Let's manually make a replacement table to match a few of the remaining values. 

The first few company names that don't have a match should be 'acme corporation', 'blue sky analytics', and 'market star'. We can make a dictionary to manually match these names to the companies table.

```
company_corrections = {
    'acme corporation': 'acme corp',
    'blue sky analytics': 'bluesky analytics',
    'market star': 'marketstar inc'
}
```

Use the [replace method](https://pandas.pydata.org/pandas-docs/version/2.1.4/reference/api/pandas.DataFrame.replace.html) to correct these company names in the job_postings table.

**Bonus:** Do this after solving the remaining questions. If you have a large number of strings to try and match, sometimes manually changing them is not feasible. In cases like that you can try out fuzzy matching. See the tutorial [here](https://www.datacamp.com/tutorial/fuzzy-string-python). Attempt to use fuzzy matching to correct the company names.


### Cleaning Salary Ranges

Now, let's clean up the salary range information. Do the following:
* Remove non-numeric characters except hyphens. Warning: Some listings may use “k” or “K” to indicate thousands (e.g., “65k”). Make sure to convert these to numeric values (e.g., 65000).    
* For listings that give a salary range, split those ranges into salary_min and salary_max.  
* Convert the salary values to a numeric type and then compute a salary_avg.

### Cleaning Locations

* Normalize spacings and commas, and split into a city and state column. Hint: You may find it helpful to remove commas first, then split on the last space. See https://pandas.pydata.org/docs/reference/api/pandas.Series.str.rsplit.html#pandas.Series.str.rsplit. 
