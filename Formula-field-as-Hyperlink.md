IF(Account.RecordType.Name = "Household",
   IF(
					  ISBLANK(npsp__Primary_Contact__r.Joint_Gift__c ), 
						        NULL,
						        HYPERLINK("/"&npsp__Primary_Contact__r.Joint_Gift__c,npsp__Primary_Contact__r.Joint_Gift_Name__c,'_blank')
					        ),
IF(ISBLANK(Account.Joint_Gift__c), 
			            NULL,
				           HYPERLINK("/"&Account.Joint_Gift__c,Account.Joint_Gift_Name__c,'_blank')
            )
)

-----------------------------------------------------------------------------------------------------------------------------------------------
HYPERLINK("/"&Id value or link,text to display,'target type')
HYPERLINK("/"&Account.Joint_Gift__c,Account.Joint_Gift_Name__c,'_blank')