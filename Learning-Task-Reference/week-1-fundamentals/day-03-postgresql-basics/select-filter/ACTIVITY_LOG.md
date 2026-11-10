About select-filter:
-> These four clauses form the foundation of retrieving data
-> They allow you to ask the database for specific columns (SELECT), 
        filter for specific conditions (WHERE), 
        sort the results (ORDER BY), and 
        restrict how many rows you get back (LIMIT).

Flow:

Write SQL in one order, but the database engine evaluates it in a different logical order. 
The engine processes the flow like this:
1. FROM: Identifies which table holds the data.
2. WHERE: Filters out any rows that don't match our condition.
3. SELECT: Grabs only the specific columns you asked for from the remaining rows.
4. ORDER BY: Sorts that final result set (e.g., alphabetically or highest to lowest).
5. LIMIT: Chops off the bottom of the list, returning only the top X number of rows.

Why?
-> In real world, table holds millions of records.
-> If we just ran SELECT * FROM deals without a WHERE or LIMIT clause, it would pull massive amounts of data into your system's memory.
-> It leads to freeze your database, crash your application, and spike your cloud computing costs.

How will i know it's working?
-> Verify it by running the query and inspecting the output table in your terminal or database client. 
Eg:
-> If you set a LIMIT 5, you count the rows. If you filtered WHERE amount > 1000, you visually check the amount column to ensure no values are 1000 or below. 
-> If you used ORDER BY created_at DESC, you check that the dates go from newest to oldest.