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
