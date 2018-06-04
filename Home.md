This wiki will describe the NSW eTendering API, it's use, parameters, and associated codelists and upstream dependencies.

Requests to the search API are made using the same parameters as are used in the [eTendering advanced search](https://tenders.nsw.gov.au/?event=public.advancedsearch.home), and return the same limited set of fields. So for example [this advanced search](https://tenders.nsw.gov.au/?publishfrom=&location=&closeto=&rfttype=proposed%2Cpublished%2Cclosed%2Carchived&keywordtypesearch=AllWord&keyword=test&event=public%2Eadvancedsearch%2ErftStep2&agencyStatus=%2D1&numagencystatus=%2D1&category=&publishto=&departmentuuid=&startRow=45&tendertypeuuid=&agencyuuid=&multype=archived%2Cclosed%2Cpublished&closefrom=&orderBy=Close%20Date%20%26%20Time%20%2D%20Descending&type=rftEvent&ResultsPerPage=15) will return the same result set as [this API search](https://tenders.nsw.gov.au/?publishfrom=&location=&closeto=&rfttype=proposed%2Cpublished%2Cclosed%2Carchived&keywordtypesearch=AllWord&keyword=test&event=public%2Eapi%2Etender%2Esearch&agencyStatus=%2D1&numagencystatus=%2D1&category=&publishto=&departmentuuid=&startRow=45&tendertypeuuid=&agencyuuid=&multype=archived%2Cclosed%2Cpublished&closefrom=&orderBy=Close%20Date%20%26%20Time%20%2D%20Descending&type=rftEvent&ResultsPerPage=15).
The complete set of fields for individual records are available from the view API, using a recordUUID discovered through the search.

The API is available through a number of URLs:
        
    Tender search (Request For Tender and Scheme)
        ?event=public.api.planning.search&type=rftEvent
        &rftType=proposed%2Cpublished%2Cclosed%2Carchived
        &agencyUUID=[agencyUUID]
        &departmentUUID=[departmentUUID]
        &keyword=[search keyword]
        &publishFrom=dd-MMM-yyyy
        &publishTo=dd-MMM-yyyy
        &closeFrom=dd-MMM-yyyy
        &closeTo=dd-MMM-yyyy
        &tenderTypeUUID=[tendertypeUUID]
        &location=[locationUUID]
        &startRow=[int]
        &modifiedFrom=dd-MMM-yyyy
        &submit=Search
        
    Contract search (Contract Notice)
        ?event=public.api.contract.search&type=cnEvent
        &invalidEventName=public.advancedsearch.checkTypeSearch
        &rftType=proposed%2Cpublished%2Cclosed%2Carchived
        &agencyUUID=[agencyUUID]
        &agencyStatus=-1
        &departmentUUID=[departmentUUID]
        &keyword=[search keyword]
        &publishFrom=dd-MMM-yyyy
        &publishTo=dd-MMM-yyyy
        &valueFrom=dd-MMM-yyyy
        &valueTo=dd-MMM-yyyy
        &supplierName=[supplier name]
        &supplierABN=
        &RFTID=[a specific RFT ID]
        &contractFrom=dd-MMM-yyyy
        &contractTo=dd-MMM-yyyy
        &startRow=[int]
        &modifiedFrom=dd-MMM-yyyy
        &submit=Search

    Planned Procurement search
        
    Contract search (Standing Offer Notice)
        ?event=public.api.contract.search&type=sonEvent
        &invalidEventName=public.advancedsearch.checkTypeSearch
        &rftType=proposed%2Cpublished%2Cclosed%2Carchived
        &agencyUUID=[agencyUUID]
        &agencyStatus=-1
        &departmentUUID=[departmentUUID]
        &keyword=[search keyword]
        &publishFrom=dd-MMM-yyyy
        &publishTo=dd-MMM-yyyy
        &valueFrom=dd-MMM-yyyy
        &valueTo=dd-MMM-yyyy
        &supplierName=[supplier name]
        &supplierABN=
        &RFTID=[a specific RFT ID]
        &contractFrom=dd-MMM-yyyy
        &contractTo=dd-MMM-yyyy
        &startRow=[int]
        &modifiedFrom=dd-MMM-yyyy
        &submit=Search
        
Individual object views are available by passing the UUID of an object discovered using the search.

    Individual Planned Procurement view
        ?event=public.api.planning.view
        &PlannedProcurementUUID=6C713846-F502-9A2E-DAEAF329346BA226
    Individual tender view (Request For Tender and Scheme)
        ?event=public.api.tender.view
        &RFTUUID=AB473223-0E1B-F452-69D9899F409F6FAE
    Individual contract view (Contract Notice and Standing Offer Notice)
        ?event=public.api.contract.view
        &CNUUID=D3D64056-DDCE-933B-DA1E77914452D4B1
