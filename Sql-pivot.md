 declare @query NVARCHAR(max)  
  DECLARE @cols AS NVARCHAR(MAX)  
   select  cc.FieldDescription ,case when (fv.ValueText='' and vm.Value!='') then vm.Value else fv.ValueText end ValueText  
   ,d.DocumentName into #temp  
   From  CRM_Forms aa       
   inner join CRM_FormDetails bb on aa.id = bb.form_id        
   inner join CRM_FieldMaster cc on bb.field_id = cc.field_ID  
   
  -- inner join CRM_FieldVsCategory dd on cc.CategoryId=dd.CategoryId      
   left join CRM_LeadDTL fv on (fv.FieldID=bb.field_ID and  fv.Lead_HdrID=@LeadName)      
   left join CRM_LeadsDocuments d on d.field_id =fv.FieldID    
   left join CRM_FieldValueMaster vm on (vm.field_ID=fv.FieldID and vm.id= fv.ValueID)    
   where bb.isActive=1 and bb.ProjectId=2  
  
 
  select @cols = STUFF((SELECT ',' + QUOTENAME(FieldDescription)   
       from #temp  
       group by FieldDescription                      
     FOR XML PATH(''), TYPE  
     ).value('.', 'NVARCHAR(MAX)')   
    ,1,1,'')  
  
  set @query = N'SELECT ' + @cols + N' from   
      (  
      select ValueText, FieldDescription  
      from #temp  
     ) x  
     pivot   
     (  
      max(ValueText)  
      for FieldDescription in (' + @cols + N')  
     ) p '  
     
  exec sp_executesql @query;  