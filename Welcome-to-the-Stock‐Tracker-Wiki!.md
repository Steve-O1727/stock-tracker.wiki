# Why?
I built this to track stocks outside of platforms online to collate the data I wanted, and color code it for an easy visual to know how I am doing. I have shared it a few times, and it was liked, so sharing it with the world. 

This tracks performance by price and lets users identify when earnings dates are coming up. The magic of this table is in the middle, in columns I through M. In a quick visual glance, a user can see how their portfolio is doing.

## What it does:
* The I Column calculates the current price, delayed 15 minutes, according to the market.
* The J column calculates how many days the ticker symbol is owned or watched.
* The K column calculates the current rate of return percentage vs. rebalance cost. 
     * The cell value default color is light green.
     * If the cell value is less than 0, then the field turns light red.
     * If the cell value is less than -5%, then the field turns dark red.
     * If the cell is greater than 2.5%, then the field turns dark green.
* The L column calculates the current rate of return in dollars with shares bought vs. rebalance cost.
     * The cell value default color is light green.
     * If the cell value is less than $0, then the cell turns red.
* The M column calculates days to earnings. When this number gets to 5 or less, the field turns red.

## Columns:
## How to set this table up for the user's own needs: What to enter by hand (all color-coded with a yellow background):
* The A column cell is to hand-enter the ticker symbol found to watch or track.
* The B column cell is to hand-enter the date bought or found.
* The C column cell is to hand-enter the next earnings date. If what is being tracked is a mutual fund or index, then leave this blank.
* The D column cell is to hand-enter an account. If a person has multiple accounts, this can be entered here (great for tracking).
* The E column cell is to hand-enter a short description.
* The F column cell is to hand-enter how many shares were bought. If just tracking then don't enter anything.
* The G column cell is to hand-enter the cost of the shares when bought or sold.
* The H column cell is to hand-enter the rebalance cost. If is this the first time entering, then enter the same cost as the "Bought or Found Cost".
* The N column is a space for a note and is hand-entered.

### Columns O through W, if values in these fields are changed then it changes other fields in the worksheet. Yet, these fields also provide nice pricing insight into the past.

## Rows:
* The first three are header and topic rows.
* Then it is individual tickers.
* Then there is a black row, this is just meant to divide sections of the table.
* There is a field called "Owned Securities Since Rebalance". This showcases how the portfolio is doing from a dollar gain-and-loss perspective.
* Then there are, for comparison, the tickers of NASDAQ, Dow Jones, and SPY (for mimicking the S&P).

To view this [click here](https://docs.google.com/spreadsheets/d/12YDNTUAKzST3DtnCbjrbXJ_iSKp5a4Im4Gc83XloN6s/edit?usp=sharing).
