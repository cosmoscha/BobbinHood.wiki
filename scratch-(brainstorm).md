your MVP list is 

* Dashboard + Portfolio
* Asset/Stock Detail
* Watchlist
* login/logout/signup/demo, all that jazz. I think I did that in db authenticate idk, its been a long break dude
* (time permitting) search feature


database setup-

Portfolio/dashboard will be a joins table that links together all the different stocks with that specific account
-it will have information such as (columns)-
* gain/loss (user)
* quantity
* % of the account
* current price (from stock)
* cost basis/ how much money worth of stocks you have of that security (user)

asset/stock detail will be an individual table that contains information such as
* current price,
* market cap, 
* rating
* chart (op)
* earnings and financial statements(op)

-watchlist will simply be another joins table that links and lists all the stocks you want (how is this different from your portfolio?)
-search feature will be just that, a search feature. No database necessary, although it will be searching the stock database

in summary, the tables you need to create are

* Dashboard/portfolio (joins the stock and user table)
* asset/stock table, linked to dashboard, watchlist
* user table
* watchlist table
* balance table (how much money you have in what including cash, will link to the dashboard but my instinct says it might be better to keep separate)







