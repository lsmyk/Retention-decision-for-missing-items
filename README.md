# Retention-decision-for-missing-items
This Python script uses SQL (via DuckDB) to calculate combinations of different criteria chosen by selectors when they are deciding to replace/not replace missing or lost library copies.
Criteria list:
Criteria Number	Criteria	Key Number	Notify Selector	Do Not Notify Selector
1		Titles Purchased in two calendar Years		All cases	N/A
2		Perpetual Access	-	All Cases	All cases
3		Titles with 2+ Uses in Last Year	-	All cases	N/A
4.1		Titles purchased 3 years ago.  No Use, OCUL CF Sites		Held by ≤4 sites	N/A
4.2		Titles Last 3 Years, No Use, OCUL CF Sites		N/A	Held by ≥5 sites
5.1		Titles 4+ Years Old, Limited Use (3 or Fewer Uses in Last 3 Years), OCUL CF Sites		N/A	Held by ≥5 sites
5.2		Titles 4+ Years Old, More Use (4 or more uses in Last 2 Years)		All cases	N/A
5.3		Titles 4+ Years Old, OCUL CF Sites		Held by ≤4 sites	N/A
6	N/A	Reserved			
7		STEM Titles Publication Date > 5 Years, OCUL CF Sites		N/A	Held by ≥5 sites
8		AHSS Titles Publication Date > 10 Years, OCUL CF Sites		N/A	Held by ≥5 sites
9		AHSS Titles Publication Date > 10 Years, OCUL CF Sites		Held by ≤4 sites	N/A
10	AHSS Titles Publication Date > 10 Years, 5+uses 		All cases	N/A
