# RICO_PA3

# Problem 1

### OVERVIEW

A demonstration of loading a .csv file into a data frame using pandas. The first and last five rows of the matrix is displayed.

### CODE

First, implement the pandas library into the code.

    import pandas as pd

To load the .csv file into a dataframe, use `pd.read_csv()` then assign it into a variable.

    cars = pd.read_csv('cars.csv')

To display the first and last 5 rows of the matrix, use the `.head()` and `.tail()` functions respectively.

    cars.head()
    cars.tail()

**FULL CODE**

    import pandas as pd

    cars = pd.read_csv(`cars.csv`)

    cars.head()
    cars.tail()

###OUTPUT

    cars.head()
> <img width="668" height="225" alt="image" src="https://github.com/user-attachments/assets/2738d038-ab4e-4da5-a295-ec28859f2160" />

    cars.tail()
> <img width="643" height="232" alt="image" src="https://github.com/user-attachments/assets/eaf2c9b2-01e9-49bb-9cc0-1c6716a7641c" />




# Problem 2

### OVERVIEW

A demonstration of subsetting, slicing, and indexing operations on pandas dataframes. The same library and .csv file are used. Therefore, the importing and loading code/procedure for the library and .csv file are the same.


### CODE

##### A

To display the first five rows with odd number columns, usethe `.iloc()` function. Set the first parameter to `0:5`, which selects the rows ranging from 0 to 5. Set the second parameter to `1:10:2` which selects the columns ranging from 1 to 10 with an increment of 2.

    cars.iloc[0:5,1:10:2]

**OUTPUT**

> <img width="273" height="214" alt="image" src="https://github.com/user-attachments/assets/adb71968-00c8-4b7a-8e9d-e68927622da2" />

##### B


To Display the row that contains the 'Model' of the "Mazda RX4', use the `.loc()` function and set its first parameter as a condition where if the 'Model' column is equal to 'Mazda RX4', the row will be selected. To display all columns, use `:` as the second parameter of the function.

    cars.loc[(cars['Model'] == 'Mazda RX4'), :]

**OUTPUT**

> <img width="606" height="71" alt="image" src="https://github.com/user-attachments/assets/d47b5c76-3542-403c-831f-bab4171d8bf6" />

##### C

To display the 'cyl' column repeat the code and procedure from the previous method and replace the 'Model' condition to 'Camara Z28' and set the second parameter as `'cyl'`.

cars.loc[(cars['Model'] == 'Camaro Z28'), ['cyl']]

**OUTPUT**

> <img width="78" height="85" alt="image" src="https://github.com/user-attachments/assets/f77a02fa-756d-4e28-8fc0-b630a3da9261" />

##### D

To determine the specific columns of specific models, first determine the location of the rows where the specific models are present. Using the `.index()` function to determine the row location of the specific models. Place `[0]` at the end to only output the location and not the dataype. Store into a variable and create one  for each model.

    Mazda_RX4_Wag_Index = cars.index[cars['Model'] == 'Mazda RX4 Wag'][0]
    Ford_Panter_L_Index = cars.index[cars['Model'] == 'Ford Pantera L'][0]
    Honda_Civic_Index = cars.index[cars['Model'] == 'Honda Civic'][0]
    print(
        Mazda_RX4_Wag_Index,
        Ford_Panter_L_Index,
        Honda_Civic_Index)

> 1 \
> 28\
> 18

Finally, use the `.loc()` function and reference  the model variables into the first parameter (enclosed by a square bracket and separated by commas) and set the second parameter as 'cyl' and 'gear' (also enclosed by a square bracket and separated by a comma)

    cars.loc[[Mazda_RX4_Wag_Index, Ford_Panter_L_Index, Honda_Civic_Index], ['cyl','gear']]

**OUTPUT**

>  <img width="130" height="154" alt="image" src="https://github.com/user-attachments/assets/ca6acb30-1d69-48b2-b069-9cce55f9064f" />
