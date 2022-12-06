You can pass a dataframe to specify panel argument. When you do:

- If there are missing values in specify panel dataframe, it will return an error
- If not all samples in your data set are included int he sample panel pair df, it will assign "no" to any samples missing and assume you don't want those annotated. 