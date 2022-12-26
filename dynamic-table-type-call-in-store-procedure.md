   -- DECLARE @tblTypeEmployee DynamicBulkFieldValue      
----Inserting some records    
INSERT INTO @tblTypeEmployee (fieldid,fieldvalue)     
VALUES ('role_name','test update final Done') ,  
  ('isactive','1')     
-- Executing procedure    
EXEC usp_bulk_update_dynamic  @tblTypeEmployee,'cms_role_master','role_id',5 