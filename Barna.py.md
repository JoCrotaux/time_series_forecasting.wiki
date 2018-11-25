Barna.py est un header contenant des fonctions susceptibles de nous être utile.
***


* `loadData(filepath)`:
		load price in text file and convert it into numpy aray

* `loadCandle(filepath)`:
		load candle in text file and convert it into numpy matrix
		cfr CAC40 2006-2015 daily [open high low close]

* `calculateVariation(np_series, horizon = 1)`:
		Return variation between serie in t and t+horizon

* `displayPlot(np_series)`:
		Plot a serie

* `displayHist(np_series, horizon = 1, bins = 50)`:
		Histogram of an array of variations 

* `pointsPivot(np_matrix)`:
		Calculate Pivot Points, Resistances and Supports from one tic to the next one
			order in  input np_matrix : [open high low close]
			output np_matrix [SIZE : len(np_matrix) Lines, 7 Columns] : PP, R1, S1, R2, S2, R3, S3

*  `Bollingers(np_series, mm = 20, a=2)`:
		Calculate moving averages of a numpy serie and related bollingers bands
			output np_matrix [SIZE : len(np_matrix) Lines, 3 Columns] : MA, bollinger_up, bollinger_down

* `plotBollingers(np_series, bollingers, window = 20, scale=1.96)`:#ATTENTION PROBLEM

* 
