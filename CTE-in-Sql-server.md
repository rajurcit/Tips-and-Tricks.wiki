 -- =========================================================  
-- Creted By    : Raju Kumar Gupta  
-- Created Date : 08/02/2018  
-- Sp Name      : GetAgentProductivity_S P   '2018-02-12','2018-02-12'    
-- =========================================================  
Create Proc [dbo].[GetAgentProductivity_SP] (    
@dDate datetime,
@ToDate datetime
)    
as    
Begin     

--declare @dDate datetime=GETDATE();   
--declare @ToDate datetime=GETDATE();   
  
WITH CTE_Table  
     AS (  
     Select fm.AgentID,tu.AgentName, COUNT(*) as mlpcount from NewFrontierMaster (nolock) as fm  
     left join tblUserFrontier tu on tu.AgentEmpCd=fm.AgentID   
     where -- convert(varchar(11),DDate,101) = convert(varchar(11),@dDate,101)  and   
    --  MLPDWQType='MLP' and QUEUTYPE='MLP' and
     convert(varchar(11),ddate,101) between convert(varchar(11),@dDate,101) and convert(varchar(11),@ToDate,101)
     Group by fm.AgentID, tu.AgentName         
      ), 
     CTE_MLP as (  
     Select fm.AgentID,tu.AgentName, COUNT(*) as mlpcount from NewFrontierMaster (nolock)as fm  
     left join tblUserFrontier tu on tu.AgentEmpCd=fm.AgentID    
     where -- convert(varchar(11),DDate,101) = convert(varchar(11),@dDate,101)    and 
      MLPDWQType='MLP' and QUEUTYPE='MLP'  and convert(varchar(11),ddate,101) between convert(varchar(11),@dDate,101) and convert(varchar(11),@ToDate,101)
    Group by fm.AgentID, tu.AgentName      
     ),  
   CTE_Portin as (  
     Select fm.AgentID,tu.AgentName, COUNT(*) as Portin from NewFrontierMaster (nolock)as fm  
     left join tblUserFrontier tu on tu.AgentEmpCd=fm.AgentID    
     where -- convert(varchar(11),DDate,101) = convert(varchar(11),@dDate,101)    and 
      MLPDWQType='DWQ' and QUEUTYPE='Porting Selected on Order'  and convert(varchar(11),ddate,101) between convert(varchar(11),@dDate,101) and convert(varchar(11),@ToDate,101)
    Group by fm.AgentID, tu.AgentName      
     ),  
   CTE_CCCI as (  
        Select fm.AgentID,tu.AgentName, COUNT(*) as CCCI from NewFrontierMaster (nolock) as fm  
     left join tblUserFrontier tu on tu.AgentEmpCd=fm.AgentID   
  where -- convert(varchar(11),DDate,101) = convert(varchar(11),@dDate,101)  and   
   MLPDWQType='DWQ' and QUEUTYPE='Confirm Credit Check Information'  and convert(varchar(11),ddate,101) between convert(varchar(11),@dDate,101) and convert(varchar(11),@ToDate,101)  
       Group by fm.AgentID, tu.AgentName      
      ),  
   CTE_CallRequired as (  
      Select fm.AgentID,tu.AgentName, COUNT(*) as CallRequired from NewFrontierMaster (nolock) as fm  
     left join tblUserFrontier tu on tu.AgentEmpCd=fm.AgentID   
  where-- ddate = convert(varchar(11),@dDate,101)     and
   MLPDWQType='DWQ' and QUEUTYPE='Call Required' and ddate between convert(varchar(11),@dDate,101) and convert(varchar(11),@ToDate,101) 
    Group by fm.AgentID, tu.AgentName       
      ),  
   LNPVerify as (  
   Select fm.AgentID,tu.AgentName, COUNT(*) as LNPVerify from NewFrontierMaster (nolock)  as fm  
     left join tblUserFrontier tu on tu.AgentEmpCd=fm.AgentID  
   where --convert(varchar(11),DDate,101) = convert(varchar(11),@dDate,101)   and  
    MLPDWQType='DWQ' and QUEUTYPE='LNP Verify'   and convert(varchar(11),ddate,101) between convert(varchar(11),@dDate,101) and convert(varchar(11),@ToDate,101)
    Group by fm.AgentID, tu.AgentName      
      )  
      ,  
   OtherQueues as (  
   Select fm.AgentID,tu.AgentName, COUNT(*) as OtherQueues from NewFrontierMaster (nolock)  as fm  
     left join tblUserFrontier tu on tu.AgentEmpCd=fm.AgentID  
   where -- convert(varchar(11),DDate,101) = convert(varchar(11),@dDate,101)  and   
   MLPDWQType='DWQ' and QUEUTYPE not in('LNP Verify', 'Call Required','Confirm Credit Check Information','Porting Selected on Order','MLP' )     
   and convert(varchar(11),ddate,101) between convert(varchar(11),@dDate,101) and convert(varchar(11),@ToDate,101)
    Group by fm.AgentID, tu.AgentName     
      )         
      ,  
   TotalOrder as (  
   Select fm.AgentID,tu.AgentName, COUNT(*) as Total from NewFrontierMaster (nolock)  as fm  
     left join tblUserFrontier tu on tu.AgentEmpCd=fm.AgentID  
   where --convert(varchar(11),DDate,101) = convert(varchar(11),@dDate,101) and
    convert(varchar(11),ddate,101) between convert(varchar(11),@dDate,101) and convert(varchar(11),@ToDate,101)      
     Group by fm.AgentID, tu.AgentName     
    )    
      
SELECT cte.AgentID,cte.AgentName, ord.Total as [Total Order],mlp.mlpcount as MLP, po.Portin,cc.CCCI,cr.CallRequired,lnp.LNPVerify,oth.OtherQueues as [Other DWQ] FROM CTE_Table as cte  
left join CTE_Portin po on po.AgentID=cte.AgentID   
left join CTE_CCCI cc on cc.AgentID=cte.AgentID   
left join CTE_CallRequired cr on cr.AgentID=cte.AgentID   
left join LNPVerify lnp on lnp.AgentID=cte.AgentID   
left join OtherQueues oth on oth.AgentID=cte.AgentID   
left join TotalOrder ord on ord.AgentID=cte.AgentID  
left join CTE_MLP mlp on mlp.AgentID=cte.AgentID
 
  
  End  
        