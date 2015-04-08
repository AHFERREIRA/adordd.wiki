Welcome to the adordd wiki!

Please be aware that this is still a trial release and although its not finnished yet  you can start test it for testing its functionality.

Please check the adordd.prg to see the way of the approach to this problem and how we try to emulate the ISAM dbf we are all using in our applications.

The idea is to use adordd without any change in the app code no matter what DB you will be using.

For this to happen might be needed (depending of your way of coding) a field in each table AUTOINC HB_RECNO
This field is to be used as RECNO and to simulate the traditional ISAM behaviour.
Its still possible to work without this field but some code changes might be needed.

To start using adordd:

1) Check FUNCTION ListIndex(nOption)  in adordd.prg and build your own index array accordingly to the specs.

2) FUNCTION ListTmpNames() and fill the array with temporary index file names you use. (only checks first 4 letters)

2) Include adordd.ch in you prgs

3) Adjust ADO_OPEN providers to your needs 

4) To test concurrent access view ADOBEGINTRANS, ADOCOMMITTRANS and ADOROLLBACKTRANS and enable it commenting the first RETURN .T.. Please be aware that after changes will only be saved after calling DBCOMMIT.

You are ready to go!

Your comments and test results are most welcome!

NOTES:
The main problem is accurate record positioning.
The only solution I could find is the table with a field AUTOINC HBRECNO.

The code its already prepared to both situations but be advise that without this new field can't run exactly the same app code. The adordd can work also with bookmarks if supported otherwise absoluteposition.

Please remember that changing index order and seeking more than one field in the expression will build a new recordset thus situations like described below are probably impossible without field HBRECNO.

ex1

nrec := recno() //actual recordset
set order to anther order //new recordset
go to nrec // only by pure luck it results because nrec refers to previous recordset.

ex2

nrec := recno() //actual recordset
seek " 123" // index expression filed1 len(3) field2 len(5) 2 field in seek exp means new recordset with
where clause.
do while ....
....
skip
enddo
resetseek() //returning to previous recordset

go to nreg //it might work if we save and restore previous set otherwise it not guaranteed.

Besides this it seems that all navigation,relations, seek, find,adding records and updating through the recordset its close to an end. 
