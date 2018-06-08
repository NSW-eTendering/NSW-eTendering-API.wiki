* **Object**
 * **Endpoint**
   * **Parameters**

* Planned Procurement search
 * ?event=public.api.planning.search
   * agencyUUID=[UUID]  
departmentUUID=[UUID]  
keyword=keywordORtender.id  
modifiedFrom=dd-MMM-yyyy  
modifiedTo=dd-MMM-yyyy  
AgencyRef=tender.id  
category=integer,category=integer  
* Tender search (Request For Tender and Scheme)	
 * ?event=public.api.tender.search	
   * rftType=proposed|published|closed|archived  
agencyUUID=[UUID]   
departmentUUID=[UUID]  
keyword=keywordORtender.id  
publishFrom=dd-MMM-yyyy  
publishTo=dd-MMM-yyyy  
closeFrom=dd-MMM-yyyy  
closeTo=dd-MMM-yyyy  
tenderTypeUUID=[UUID]  
.  
category=integer,category=integer  
location=[UUID],location=[UUID]  
startrow=[int}
	 	 
* Contract search (Contract Notice)	
 * ?event=public.api.contract.search&type=cnEvent	
   * keyword=keywordORaward.id  
publishFrom=dd-MMM-yyyy  
publishTo=dd-MMM-yyyy
modifiedFrom=dd-MMM-yyyy  
.  
agencyUUID=[UUID]  
departmentUUID=[UUID]  
valueFrom=number  
valueTo=number  
supplierName=supplierName  
supplierABN=12345678901  
RFTID=tender.id  
category=integer,category=integer  
contractFrom=dd-MMM-yyyy  
contractTo=dd-MMM-yyyy  ]  
startrow=[int}
	 	 
* Contract search (Standing Offer Notice)	
 * ?event=public.api.standingoffer.search&type=sonEvent	 
   * keyword=keywordORaward.id  
publishFrom=dd-MMM-yyyy  
publishTo=dd-MMM-yyyy  
modifiedFrom=dd-MMM-yyyy  
.  
agencyUUID=[UUID]  
departmentUUID=[UUID]  
supplierName=supplierName  
supplierABN=12345678901  
RFTID=tender.id  
standingOfferFrom=dd-MMM-yyyy  
standingOfferTo=dd-MMM-yyyy  
category=integer,category=integer  
piggyback=0|1  ]  
startrow=[int}
	 	 
* Individual Planned Procurement view	
 * ?event=public.api.planning.view
   * plannedProcurementUUID=[UUID]
 
* Individual tender view (Request For Tender and Scheme)	
  * ?event=public.api.tender.view	
    * RFTUUID=[UUID]

* Individual contract view (Contract Notice and Standing Offer Notice)	
 * ?event=public.api.contract.view
   * CNUUID=[UUID]  
_or_  
SONUUID=[UUID]
	 	 

 
Notes:
Category is the first two digits of the UNSPSC code found at https://www.unspsc.org/search-code