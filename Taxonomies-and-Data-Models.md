# User 
 -  Can authenticate
 -  Can have more than one Budget
 -	Can delete budget 

### User Structure 
	Name: Name of user 
	id: key for this user 
	auth_token: federated token used by user to authenticate
	auth_provider: federated id provider for this user
  

# Budget 
 - Contains an expenses log 
 - Contains a shopping list 
 - Contains an income log 
 - Contains Budget Reports
 - Contains a spending plan 


### Budget Structure 
	Name: Name of the budget 
	Period: The date/time range the budget is valid in
	Amount in: Amount of resources this budget has been allocated
	Amount out: Amount of resources this budget had expended
	id: key that identifies this budget 


# Expense Plan
 - This a curated list of chunks one needs to spend
 - Each budget contains only one of these 

## Expense Plan Item 
 - This is an area for a planned chunk of expense in a budget e.g `Household`

### Expense Plan Item Structure
	Name: Name of the item to be bought
	Due Date: The date the item needs to be bought by 
	Comments: Any comments to go with this shopping item 
	Category: Category of this planned expense

# Shopping List
 - Contains a list of broken down planned purchases for this bugdet
 - Budgets will contain at least one of these

## Shopping List Item 
 - This is an item of purchase for this budget 

### Shopping List Item Structure 
	Name: Name of item to be purchased 
	Price: Price of item to be purchased
	Location: Location of purchase for this item 
	Category: Category that this shopping item falls under from it's expense plan item 
	Type: The type of purchase that this item falls under 

# Expense Log 
 - This is an accumulated list of all expinditures that have been done in this budget
 - Budgets will contain at least one of these

## Expense 
 - This is any transaction that requires a credit from this budgets allocated amount

### Expense Structure
	Date: Date when this amount was spent
	Name: The label of this expense 
	Cost: Amount of money spent for this 
	Type: This is the type of expenditure this should be derived from the ones set for this budget
	Category: This is the category this expenditure falls under 
	Payment Method: This si the method of payment used for this expense
	
# Income Log 
 - This is an accumulated list of amounts of money allocated to this budget 
 - Each budget will have at least one of these 

## Income Log Item 
- This is every instance where this budget has gotten money allocated to it 

### Income Log Item Structure
	Name: the label for the income
	Amount: Amount allocated 
	Type: Type of income 
	Date: Date available 
	Comments: Any Comments 
	id: Id of income item

# Reports / Stats
