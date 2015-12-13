# Queries

The two database files of concern are:

**FILE1:** 

	~/Library/Containers/com.apple.iBooksX/Data/Documents/BKLibrary/BKLibrary-1-091020131601.sqlite
	
**FILE2:** 

	/Users/shrsv/Library/Containers/com.apple.iBooksX/Data/Documents/AEAnnotation/AEAnnotation_v10312011_1727_local.sqlite

## Query#1 in FILE1

Select all titles available in the iBooks library:

    select ZTITLE from ZBKLIBRARYASSET;
    
## Query#2 in FILE2

Get all asset ids that have at least one annotation (no duplicates):

	select count(*), ZANNOTATIONASSETID from ZAEANNOTATION where ZANNOTATIONREPRESENTATIVETEXT IS NOT NULL group by ZANNOTATIONASSETID;
