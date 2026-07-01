# Exercise 2: Data Extraction Template

## objective
**Extract structured data from unstructured input.**

1. **Unstructured Input Example**
John Doe, age 29, lives in Paris and works as a software engineer.

2. **Template Prompt**
Extract the following fields from the text: Name, Age, Location, Occupation. Return the output in JSON format and If a field is missing, return null for that field.

3. **Test Case 1**
***Input:*** John Doe, age 29, lives in Paris and works as a software engineer.

***Output:***
{
  "Name": "John Doe",
  "Age": 29,
  "Location": "Paris",
  "Occupation": "Software Engineer"
}

4. **Test Case 2**
***Input:*** Maria Lopez is a 35-year-old data analyst based in Madrid.

***Output:***
{
  "Name": "Maria Lopez",
  "Age": 35,
  "Location": "Madrid",
  "Occupation": "Data Analyst"
}

5. **Test Case 3 (Missing Field Case)**
***Input:*** David works as a graphic designer in Berlin.

***Output:***
{
  "Name": "David",
  "Age": null,
  "Location": "Berlin",
  "Occupation": "Graphic Designer"
}

6. **Validation and Consistency Check**

Across multiple inputs:

The structure remains consistent.

All required fields are always present.

Missing values are handled with null.

JSON format remains valid.

Capitalization of keys remains consistent.

### Conclusion

Using a structured extraction template:

Improves reliability

Makes outputs machine-readable

Enables automation

Reduces formatting variability
