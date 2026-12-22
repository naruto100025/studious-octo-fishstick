/*
 *    Please note this custom autoexec file is being included on compsrv, workspaceserver and batchserver sessions for this tenant.
 *
 */

/*%include "/opt/sas/amluat/config/data/amlcoresrv/ucmacros/goaml/fcf_dbconnect.sas";*/ 

%let tenant=%sysget(SASDEPLOYID);
%let AMLdbAuth=&tenant.dbAuth;
%put &AMLdbAuth;
 
/* Path definition */

%global SAS_CUST_ROOT serverNm;
%let SAS_CUST_NAME=customer_name;
%let SAS_CUST_ROOT=/dib/projects/goaml;


%put "SAS_CUST_ROOT=&SAS_CUST_ROOT";

/* VI database */
/* %let POSTGRESSRV = dib-pgfs-dev2-01.postgres.database.azure.com; */
%let POSTGRESSRV = dib-pgfs-prodsup2-01.postgres.database.azure.com;
%let POSTGRESDB  = SharedServices;
%let POSTGRES_AD = PG_amlpgdbrw_authdomain;  



/* IF - SQL Server DB */
%let AML_DB= oracle;
/* %let AML_PATH= dibdev01.vsp.sas.com;  */
%let AML_PATH= dib21au.vsp.sas.com:6660/dibprdsup01.vsp.sas.com;


/* Schemas and Authentication Domains*/
%let DB_COREVW_SCHEMA =COREVW;
%let DB_KC_SCHEMA =kc;
%let DB_CORE_SCHEMA =CORE;
/*%let DB_AML_SCHEMA =FCFCORE;*/ 
%let DB_AML_SCHEMA =CORE;
%let AUTHDOMAIN_CORE = ora_CORE_authdomain;
%let AUTHDOMAIN_COREVW = ora_COREVW_authdomain;
/*%let AUTHDOMAIN_Temp_Tables = FCFCORE;*/
%let AUTHDOMAIN_Temp_Tables = CORE;
/* %put &AUTHDOMAIN_ORACLE; */
%let DB_ARCHIVE_SCHEMA = dibarchive;
%let AUTHDOMAIN_ARCHIVE = ora_dibarchive;

/*ServerNM*/
%let serverNm= https://sasamldibstg.ondemand.sas.com/;
%let source_url = https://sasamldibstg.ondemand.sas.com;
/* %let serverNm = https://sasamldibuat.ondemand.sas.com; */
