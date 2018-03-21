## Supported Data

Person
* * First Name
* * Nick Name (Goes By Name)
* * Middle Name 
* * Last Name
* * Salutation (Title)
* * Suffix
* * Home Phone
* * Preferred Phone
* * Email
* * Home Address
* * Gender
* * Marital Status
* * * Married
* * * Single
* * * Note: All other statuses come in as Unknown with a person note of what that status is.
* * Connection Status (Member Status)
* * Record Status (Active Record)
* * * Active
* * * Inactive
* * Birthdate (date of birth)
* * Created Date Time
* * Modified Date Time
* * Family Role
* * * Adult (Head or Spous )
* * * Child 
* * * Note: Other family roles will be set to Child with a person note of what the original family position was.
* * Campus
* * * Note: The campus is set from the selected field.
* * Person Attributes (Open Fields)
* * * Each attribute in F1 will be exported as two attributes in Rock.  One for the comment and the other for the date.
* * Built-in Fields
* * * Membership Date (Date Joined)

Financial Data
* * Accounts ( Funds & Sub Funds )
* * * Name
* * Pledges
* * * Account ( fund )
* * * Start Date
* * * End Date
* * * Created Date Time
* * * Modified Date Time
* * * Total Amount (Total Pledged)
* * * Frequency
* * * * Bi – Weekly
* * * * Monthly
* * * * One-Time
* * * * Twice a Month
* * * * Weekly
* * * * Yearly
* * Transactions
* * * Account (Fund)
* * * Amount
* * * Summary (Gift Description)
* * * Transaction Code (Check Number)
* * * Transaction Date (Gift Date)
* * * Transaction Source (Payment Type)
* * * * Website (Online)
* * * * Bank Check (Check)
* * * * Onsite Collection (Cash)
* * * * NOTE: The default source will be onsite collection.
* * * Currency Type (Payment Type)
* * * * Cash
* * * * Check
* * * * Credit Card
* * * * NOTE: All other transactions will have a currency type of unknown.
* * * Created Date Time (Gift Date)
* * * NOTE: The export in ACS does not include batches.  All transactions will be added to a new batch called “Imported Transactions”.

Group Data
* * Group
* * * Name
* * * Order
* * * NOTE: Groups in ACS do not have a hierarchy.  All groups will be added to a new group type called “Imported Groups”.
* * Group Members
* * * * Role (Position)
