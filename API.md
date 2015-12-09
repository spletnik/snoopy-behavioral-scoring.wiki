# API
Snoopy also provides API to integrate it with other third party applications.

### SnoopyBehavioralScoring.getVisitorsScores ()
Returns DataTable of visitors with their scores and heat statuses. (Also used for custom report)

### SnoopyBehavioralScoring.getVisitorIdsToScore ()

Returns IDs from visitors that reached goals specified to start scoring. You specify which goals are mark to start scoring in plugin configuration. 

### SnoopyBehavioralScoring.getScore (idvisitor)

Returns only score for visitor ID that is provided as parameter. Scores are not recalculated they are returned from previously calculated data.

### SnoopyBehavioralScoring.storeVisitorData (idvisitor, data)
Stores visitor 
**SnoopyBehavioralScoring.getVisitorEmail (idvisitor)**
**SnoopyBehavioralScoring.getVisitorEmailFromJson (json_data)**
**SnoopyBehavioralScoring.matchVisitorsEmail ()**
**SnoopyBehavioralScoring.storeVisitorsEmail ()**
**SnoopyBehavioralScoring.findHeatStatus (idvisitor)**
**SnoopyBehavioralScoring.storeHeatStatuses ()**
**SnoopyBehavioralScoring.heatStatus (idvisitor)**