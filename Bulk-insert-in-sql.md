# Create table type 

`CREATE TYPE [dbo].[typGuestInfo] AS TABLE(`
	`[Name] [nvarchar](255) NULL,`
	`[MobileNo] [nvarchar](255) NULL,`
	`[Email] [nvarchar](255) NULL		`
`)`
`GO`

#Create SP 



  -- Merge insert delete query  
        MERGE [dbo].[Ed_Telemetry_Generate_Txn] AS Target  
USING @Ed_Telemetry_Gen_Txn_Rows AS Source  
ON Source.Guest_id = Target.Guest_id AND SOURCE.Telemtry_event_type = Target.Telemtry_event_type and Target.Event_id = Source.Event_id  
-- For Insert  
WHEN NOT MATCHED BY Target THEN  
    INSERT  
            (  
             [Guest_id]  
            ,[Event_id]  
            ,[Telemtry_event_type]  
            ,[isGenerated]  
            ,[Created_by]  
            ,[Created_on]  
            ,[RSVP_link]  
            ,[Entry_pass_link]  
            ,[RSVP_Img]  
            ,[EntryPass_Img]   
            )  
            VALUES(   
            Source.Guest_id,  
            Source.Event_id ,  
            Source.Telemtry_event_type ,  
            Source.isGenerated,  
            Source.Created_by,  
            Source.GETDATE(),  
            Source.RSVP_link ,  
            Source.Entry_Pass_link,  
            Source.RSVP_Img,   
            Source.EntryPass_Img    
            )  
   
-- For Updates  
WHEN MATCHED THEN   
 UPDATE SET   
        Target.isGenerated = Source.isGenerated,  
        Target.Updated_by = Source.Created_by,  
        Target.Updated_on = GETDATE(),  
        Target.RSVP_link = CASE WHEN Source.RSVP_link is not null THEN Source.RSVP_link  else Target.RSVP_link end,  
        Target.Entry_pass_link = CASE WHEN Source.Entry_pass_link is not null THEN Source.Entry_pass_link else Target.Entry_pass_link end,  
        Target.RSVP_Img = CASE WHEN Source.RSVP_Img is not null THEN Source.RSVP_Img else Target.RSVP_Img end,  
        Target.EntryPass_Img = CASE WHEN Source.EntryPass_Img is not null THEN Source.EntryPass_Img else Target.EntryPass_Img end  
  
