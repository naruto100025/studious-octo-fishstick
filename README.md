/* _STARTMACROCODE_ */
/*----------------------------------------------------------------------
/
/ SASStudio initialization file for SAS workspace connections
/
*----------------------------------------------------------------------*/

/* Get the Git version */
DATA _NULL_;
  GITVERSION = GIT_VERSION();
  CALL SYMPUT('_GITVERSION', GITVERSION);
RUN;


%MACRO resolveHomeDirectory;
	%GLOBAL _USERHOME;
	%LOCAL _HOMEVAR;

	%IF (&SYSSCP=WIN) %THEN
		%DO;
			%LET _HOMEVAR=USERPROFILE;
		%END;
	%ELSE
		%DO;
			%LET _HOMEVAR=HOME;
		%END;

	%LET _USERHOME= %SYSFUNC(SYSGET(&_HOMEVAR));

%MEND;

%resolveHomeDirectory;

%macro web_open_file(name,type);
%global _DATAOUT_NAME;
%global _DATAOUT_MIME_TYPE;
%let _DATAOUT_NAME=&name;
%let _DATAOUT_MIME_TYPE=&type;
%mend;

%macro web_open_table(table);
%global _DATAOUT_TABLE;
%if %length(&_dataout_table)=0 %then %let _DATAOUT_TABLE=&table;
%else %let _DATAOUT_TABLE=&_DATAOUT_TABLE,&table;
%mend;

%macro web_open_url(url);
%global _DATAOUT_URL;
%let _DATAOUT_URL=&url;
%mend;

%macro sgdesign();
%put ERROR: SGDesigner macro can not be invoked from SAS Studio.;
%mend;

%macro sgedit();
%put ERROR: SGEdit macro can not be invoked from SAS Studio.;
%mend;

%macro web_list_entries(catalog,type);

%let typearg=;
%let type=%upcase(&type);
%if &type^=_ALL_ and &type^=_all_ %then %let typearg= entrytype=&type;

proc catalog catalog=&catalog &typearg;
contents;
title "Catalog Entries in &catalog";
run;
quit;

%mend;

%macro web_list_catalogs(library);
	%let library=%upcase(&library);
    proc sql ;
        create table work.catalogs as select memname as Catalog, memtype as
            Type, engine as Engine from sashelp.vmember where
            libname="&library" and memtype="CATALOG";
        run;
        quit;
        title "Catalogs in &library";

    proc print data=work.catalogs;
    run;
%mend;

%macro web_replay_grseg(catalog,entry);
proc greplay nofs igout=&catalog;
replay &entry;
run;
%mend;

%macro sasstudio_get_zos_ds_info(DSN);

OPTIONS FILESYSTEM=MVS;

DATA work._sasstudio_dataset_info_;

  LENGTH XDSN $32000;
  XDSN=ZDSLIST('CATLG', &DSN, XVOLS, '');

  LENGTH XNUM 8;
  XNUM=ZDSNUM(XDSN);
  LENGTH XIDNM $4096;
  LENGTH XATTR $4096;
  LENGTH XATTRC $72;
  LENGTH XATTRN 8;
  LENGTH attributeType $10;

  DO I=1 to XNUM;
    XIDNM=ZDSIDNM(XDSN, I);
    XATTR=ZDSATTR(XIDNM, 'ALL');
    XATTRN=ZDSXATT(XATTR);

    do j=1 to xattrn;
     XATTRC=ZDSYATT(XATTR, j);
     blank_pos = index(xattrc," ");
		   key = substr(xattrc, blank_pos,99);
		   val= substr(xattrc,1,blank_pos);
		   pos = index(key, 'FILE ATTRIBUTES');
		   if (pos > 0) then do;
		      attributeType = 'FILE';
		   end;
		   else do;
			   pos = index(key, 'VOLUME ATTRIBUTES');
			   if (pos > 0) then do;
			      attributeType = 'VOLUME';
			   end;
			   else do;
				   pos = index(key, 'MIGRATED DATA SET ATTRIBUTES');
				   if (pos > 0) then do;
				      attributeType = 'MIGRATED';
				   end;
				   else do;
				      pos = index(key, '*****');
				   end;
			   end;
		   end;
		   if (pos = 0) then do;
		      output;
		   end;
		   keep key val attributeType;
    end;
  END;
 RUN;
%mend sasstudio_get_zos_ds_info;

%macro show_zos_dataset_attributes(dsn);
   %sasstudio_get_zos_ds_info(&dsn);

   data work._sasstudio_dataset_info_ds_;
       set work._sasstudio_dataset_info_;

       if strip(val)='.' then do;
           val='***NONE***';
       end;

       position = index(attributeType, 'FILE');
       if position > 0 then do;
           output;
       end;
       drop position attributeType;
   run;

   data work._sasstudio_dataset_info_vol_;
       set work._sasstudio_dataset_info_;

       if strip(val)='.' then do;
           val='***NONE***';
       end;

       position = index(attributeType, 'VOLUME');
       if position > 0 then do;
           output;
       end;
       drop position attributeType;
   run;

	proc print data=work._sasstudio_dataset_info_ds_ noobs label;
	LABEL key='Dataset Attribute'  val='00'x;
	   title1 &dsn;
	run;

	proc print data=work._sasstudio_dataset_info_vol_ noobs label;
	    title1;
		LABEL key='Volume Attribute'  val='00'x;
	run;

	proc delete data=work._sasstudio_dataset_info_
	work._sasstudio_dataset_info_ds_
	work._sasstudio_dataset_info_vol_;

%mend;

%macro validCasEnvironment( sessionName=, createSession=, returnCode=RC);

/* This section is just to give information about the CAS connection */
%let CASHOST = %SYSFUNC(GETOPTION(CASHOST));

%if (%LENGTH(&CASHOST)=0) %then %do;
    %put CASHOST is not set;
%end; %else %do;
    %put CASHOST is &CASHOST;
%end;

%let CASPORT = %SYSFUNC(GETOPTION(CASPORT));

%if (&CASPORT=0) %then %do;
    %put CASPORT is not set;
%end; %else %do;
    %put CASPORT is &CASPORT;
%end;

%let CASHOST = %SYSFUNC(GETOPTION(_CASHOST_));
%if (%LENGTH(&CASHOST)=0) %then %do;
    %put _CASHOST_ is not set;
%end; %else %do;
    %put _CASHOST_ is &CASHOST;
%end;

%let CASPORT = %SYSFUNC(GETOPTION(_CASPORT_));

%if (%LENGTH(&CASPORT)=0) %then %do;
    %put _CASPORT_ is not set;
%end; %else %do;
    %put _CASPORT_ is &CASPORT;
%end;

%let CASUSER = %SYSFUNC(GETOPTION(CASUSER));

%if (%LENGTH(&CASUSER) = 0) %then %do;
    %put CASUSER is not set;
%end; %else %do;
    %put CASUSER is &CASUSER;
%end;


%if &sessionName = %then %do;
 	%let DEFAULTSESS= %SYSFUNC(GETOPTION(SESSREF));
	%let SESSIONFOUND = %SYSFUNC(SESSFOUND(&DEFAULTSESS));
	%if (&SESSIONFOUND = 0) %then %do;
	   %put Default session &DEFAULTSESS is not available.;
       %let &returnCode=0;
    %end;
    %else %do;
	   %put Default session &DEFAULTSESS is available.;
       %let &returnCode=3;
    %end;
%end; %else %do;                                                /* Session name was specified */
	%if &createSession = %then %do;                             /* createSession not specified */
	   %let SESSIONFOUND = %SYSFUNC(SESSFOUND(&sessionName));   /* Default to false (don't create) */
	   %if (&SESSIONFOUND = 0) %then %do;
	      %put Session &sessionName is not available.;
          %let &returnCode=0;
       %end;
       %else %do;
          %put Session &sessionName already exists.;
          %let &returnCode=2;
       %end;
    %end;
    %else %do;
	   %let SESSIONFOUND = %SYSFUNC(SESSFOUND(&sessionName));  /* Does session already exist? */
       %if (&createSession = false) %then %do;                 /* User does not want to create it. */
          %put createSession is false;
	      %if (&SESSIONFOUND = 0) %then %do;
	         %put Session &sessionName is not available.;      /* Tell user it does not exist. */
             %let &returnCode=0;
          %end;
          %else %do;
             %put Session &sessionName exists;
             %let &returnCode = 2;
          %end;
	   %end;
	   %else %do;
         %put createSession is true;
         %if (&SESSIONFOUND = 0) %then %do;                    /* Session does not exist, so create it */
             cas &sessionName;
             %let SESSIONFOUND = %SYSFUNC(SESSFOUND(&sessionName));
             %if (&SESSIONFOUND = 0) %then %do;               /* Session created successfully */
                 %let &returnCode=1;
             %end;
             %else %do;
                 %let &returnCode=4;                          /* Session creation failed. */
             %end;
         %end;
         %else %do;                                           /* Session already exists, so user cannot create it */
             %put Session &sessionName already exists;
             %let &returnCode=2;
         %end;
	   %end;
	%end;
%end;


%mend validCasEnvironment;

/* This macro is used by code generated for Query nodes in an EG Process flow *
/* Conditionally delete set of tables or views, if they exists          */
/* If the member does not exist, then no action is performed   */
%macro _eg_conditional_dropds /parmbuff;

   	%local num;
   	%local stepneeded;
   	%local stepstarted;
   	%local dsname;
	%local name;

   	%let num=1;
	/* flags to determine whether a PROC SQL step is needed */
	/* or even started yet                                  */
	%let stepneeded=0;
	%let stepstarted=0;
   	%let dsname= %qscan(&syspbuff,&num,',()');
	%do %while(&dsname ne);
		%let name = %sysfunc(left(&dsname));
		%if %qsysfunc(exist(&name)) %then %do;
			%let stepneeded=1;
			%if (&stepstarted eq 0) %then %do;
				proc sql;
				%let stepstarted=1;

			%end;
				drop table &name;
		%end;

		%if %sysfunc(exist(&name,view)) %then %do;
			%let stepneeded=1;
			%if (&stepstarted eq 0) %then %do;
				proc sql;
				%let stepstarted=1;
			%end;
				drop view &name;
		%end;
		%let num=%eval(&num+1);
      	%let dsname=%qscan(&syspbuff,&num,',()');
	%end;
	%if &stepstarted %then %do;
		quit;
	%end;
%mend _eg_conditional_dropds;

/* Given a fileref and a memname and memtype, we attempt to open the
member of the directory (catalog or file system directory). We
set &member_found to 1 if it can be opened, 0 if not. */
%macro _entry_exists(fileref,memname,memtype);
%global _macro_found;
%let _macro_found = 0;
data _null_;
*-----open the directory and proceed if it can be opened-----*;
handle = dopen("&fileref.");
if handle ne 0;
*-----open the member and set the macro variable based on result-----*;
mem_handle = mopen(handle,"&memname..&memtype.",'i');
call symputx('_macro_found',mem_handle ne 0);
*-----close the member if it were opened successfully-----*;
if mem_handle then rc = fclose(mem_handle);
*-----close the directory-----*;
rc = dclose(handle);
run;
%mend _entry_exists;

/* Given a macro name, we determine if it has already been
compiled. We first look in work.sasmacr, then in the sasmacr
referenced by sasmstore (if given) and then in work.sasmacX. */
%macro _compiled_macro_exists(macro_name);
options nonotes;
%global _macro_found;
*-----try work.sasmacr first to see if the compiled macro is there-----*;
filename maclib catalog "work.sasmacr";
%_entry_exists(maclib,&macro_name.,macro);
filename maclib clear;
%if &_macro_found %then %goto done;
*-----try sasmacr referenced by sasmstore if it were specified-----*;
%let sasmstore_option = %sysfunc(getoption(sasmstore));
%if %sysfunc(getoption(mstored))=MSTORED and %length(&sasmstore_option) > 0 %then %do;
filename maclib catalog "&sasmstore_option..sasmacr";
%_entry_exists(maclib,&macro_name.,macro);
%end;

%do i=1 %to 9;
%if &_macro_found %then %goto done;
filename maclib catalog "work.sasmac&i.";
%_entry_exists(maclib,&macro_name.,macro);
filename maclib clear;
%end;

%done: options notes;
%mend _compiled_macro_exists;

%macro studio_cas_start;

%global _macro_found;
%global syscasinit;

%let syscasinit=0;

%_compiled_macro_exists(studio_cas_init);

%if &_macro_found %then %do;

%let syscasinit=1;

%studio_cas_init;

%end;
%mend studio_cas_start;

%macro studio_hide_wrapper;
	%global _studionotes;
	%global _studiosource;
	%global _studiostimer;

    %if &_studionotes = %then %do;
	    %let _studionotes=%sysfunc(getoption(notes));
	%end;
	options nonotes;

    %if &_studiosource = %then %do;
	    %let _studiosource=%sysfunc(getoption(source));
	%end;
	options nosource;

    %if &_studiostimer = %then %do;
	    %let _studiostimer=%sysfunc(getoption(stimer));
	%end;
    options nostimer;
%mend studio_hide_wrapper;

%macro studio_show_wrapper;
	%global _studionotes;
	%global _studiosource;
	%global _studiostimer;

    %if &_studionotes = %then %do;
	    %let _studionotes=%sysfunc(getoption(notes));
	%end;
	options notes;

    %if &_studiosource = %then %do;
	    %let _studiosource=%sysfunc(getoption(source));
	%end;
	options source;

    %if &_studiostimer = %then %do;
	    %let _studiostimer=%sysfunc(getoption(stimer));
	%end;
    options stimer;
%mend studio_show_wrapper;

%macro studio_show_only_notes_wrapper;
	%global _studionotes;
	%global _studiosource;
	%global _studiostimer;

    %if &_studionotes = %then %do;
	    %let _studionotes=%sysfunc(getoption(notes));
	%end;
	options notes;

    %if &_studiosource = %then %do;
	    %let _studiosource=%sysfunc(getoption(source));
	%end;
	options nosource;

    %if &_studiostimer = %then %do;
	    %let _studiostimer=%sysfunc(getoption(stimer));
	%end;
    options nostimer;
%mend studio_show_only_notes_wrapper;


%macro studio_restore_wrapper;
    %global _studionotes;
    %global _studiosource;
    %global _studiostimer;

	options &_studionotes;
	options &_studiosource;
	options &_studiostimer;

	/* Clear out values so we know they have been restored */
	%let _studionotes=;
	%let _studiosource=;
	%let _studiostimer=;
%mend studio_restore_wrapper;

options timezone='GMT+04:00';
%let requestedlocale=en-US;
%let validlocale=%SYSFUNC(getpxlocale(&requestedlocale));
%let validlocale=%trim(&validlocale);
%if %length(&validlocale) > 0 %then %do;options locale=&validlocale DFLANG=LOCALE;%end; %else %do;options locale=en_US DFLANG=LOCALE;%end;DATA _NULL_;
	ID=SYMGET("SYSUSERID");
	CALL SYMPUT("SYSUSERNAME",ID);
	RC=TSLVL('UWUUSERN','N');
	_ERROR_=0;
	IF (RC^=' ') THEN DO;
		call execute("DATA _NULL_;NAME=USERNAME();CALL SYMPUT('SYSUSERNAME',NAME);RUN;");
	END;
RUN;

FILENAME _keepalv TEMP;

options validvarname=any;
options validmemname=extend;

/* _ENDMACROCODE_ */

*****************************************************************;
*     NAME: rr_update_report_data                               *
*    TITLE: Import entities from Case - Initial Load            *
*   AUTHOR: DataScience                                  	    *
*     DATE: 12/11/2022                                          *    



			*****************************************************************;
/* Step timing: %lap writes the seconds since the previous %lap call to the log.
   It uses its own variables; startTime below is left alone because it is also
   stored in the created_at_dttm columns. */
%let lapTime=%sysfunc(datetime());
%let lapTotal=0;

%macro lap(label);
    %local now secs;
    %let now=%sysfunc(datetime());
    %let secs=%sysevalf(&now - &lapTime);
    /* An autoexec that changes the session time zone shifts the clock by a
       multiple of 15 minutes; take that shift back out */
    %let secs=%sysevalf(&secs - %sysfunc(round(&secs, 900)));
    %put NOTE: [timing] &label: %sysfunc(putn(&secs, 8.2)) seconds;
    %let lapTime=&now;
    %let lapTotal=%sysevalf(&lapTotal + &secs);
%mend lap;

/* 0. LIBNAMES AND MACRO VARIABLES */
/*  %include "/dib/projects/goaml/goaml_autoexec.sas"; */
/* %include "&SAS_CUST_ROOT/programs/aml_autoexec_update_report_data.sas";  */
%include "/dib/projects/DIB/custom_ucmacros/dib_aml_autoexec.sas";
%amlauto;
%dib_aml_autoexec;

/* filename cst_auto filesrvc folderpath='/DIB/DIB Reports/Auto_Execute'
filename='auto_execute.sas';
%include cst_auto; */
%include "&SAS_CUST_ROOT/programs/create_sar_person_added_data.sas";
%include "&SAS_CUST_ROOT/programs/create_sar_company_added_data.sas";
%include "&SAS_CUST_ROOT/programs/split_the_phones.sas";
%let startTime=%sysfunc(datetime());
 /* %let report_id=RR2026_10113;  */
proc printto log="&SAS_CUST_ROOT/logs/Initial_Load_&report_id..log" new; 
run; 
%lap(setup);
/* %let cases_id=RR2025_10014; */
/*  */
/* data null; */
/* 	set pgsql.rr_report(where=(rr_report_id="&report_id")); */
/* 	call symput ('report_code', trim(report_code)); */
/* run; */
/*  */
/* %let report_code=%upcase(%superq(report_code)); */
/*  */
/* proc sql noprint; */
/* 	create table tdc_contributing_object (transaction_key num); */
/* 	insert into tdc_contributing_object */
/* 	values (1785717000) values (1784795507) values (1785761358)  */
/* 		values (1785103917) values (1785381255) values (1785215059); */
/* quit; */
%let startTime=%sysfunc(datetime());

/* %let report_id = RR2024_1002; */
/*proc printto log="/nbr/projects/goaml/logs/Initial_Load_&report_id..log" new;
run;*/
%put &source_url;
%put _ALL_;

/* 1. INITIAL */

/* 1.A. MACROS */
%macro setStatus(code, message);
    data service_status;
        code=&code;
        message="&message";
    run;

    proc json out=_webout nosastags pretty;
        export service_status;
    run;
    quit;
%mend;

%macro checkVarExist(table, var);
    %local rc dsid;
    %let dsid=%sysfunc(open(&table));
    %let vars=;
    %if %sysfunc(varnum(&dsid, &var)) > 0 %then %do;
    &var %end;
    %let rc=%sysfunc(close(&dsid));
%mend;

%macro checkVarExistReturn(table, var);
    %local rc dsid;
    %let dsid=%sysfunc(open(&table));
    %let vars=;
    %if %sysfunc(varnum(&dsid, &var)) > 0 %then %do;
    1 %end;
    %else %do;
    0 %end;
    %let rc=%sysfunc(close(&dsid));
%mend;

/* GET RR DETAILS */
data _null_;
    set pgsql.rr_report(where=(rr_report_id="&report_id"));
    call symput('form_type_cd', trim(form_type_cd));
    call symput('rr_from_date', rr_date_from);
    call symput('rr_to_date', rr_date_to);
    call symput('report_code', report_code);
    call symput('primary_cif', primary_cif);
run;

/* GET CASE ID */
proc sql noprint;
    select compress(cases_id) into: cases_id from pgsql.rr_report where
        rr_report_id="&report_id";
quit;
%put "&cases_id";

%let cases_id=%sysfunc(compress(&cases_id));

%put "&cases_id";

/* GET CASE DETAILS */
%global sfe_disp_ids;
%let sfe_disp_ids="blank";

proc sql noprint;
    select quote(trim(sfe_disp_id)) into: sfe_disp_ids separated by ',' from
        pgsql.Alerting_Activity_to_Many where to_entity_type_id="&cases_id";
quit;

%if &sfe_disp_ids ^= "blank" %then %do;
    %let query_001=where a.disposition_id in (&sfe_disp_ids);
%end;
%else %do;
    %let query_001=where 1=2;
%end;

%global sfe_ids;
%let sfe_ids="blank";

proc sql noprint;
    select quote(trim(sfe_id)) into: sfe_ids separated by ',' from
        pgsqla.tdc_scenario_disposition_view a &query_001;
quit;
%if &sfe_disp_ids ^= "blank" %then %do;
    %let query_002=where a.scenario_fired_event_id in (&sfe_ids);
%end;
%else %do;
    %let query_002=where 1=2;
%end;
%lap(report and case details);

/* Case related parties */

/* Accounts */
proc sql ;
    select quote(trim(account_number)) into: bridge_account_numbers separated by
        ',' from pgsql.tm_case_x_acc where cases_id="&cases_id";
quit;

%if %symexist(bridge_account_numbers) %then %do;

proc sql noprint;
    create table case_account as select account_number as num from
        corevw.FSC_ACCOUNT_DIM_VIEW where account_number in
        (&bridge_account_numbers);
quit;
%end;
%else %do;

proc sql noprint;
    create table case_account (num char(200));
quit;
%end;

/* Persons and Companies */
proc sql ;
    select quote(trim(party_number)) into: bridge_party_numbers separated by ','
        from pgsql.tm_case_x_pty where cases_id="&cases_id";
quit;
%let bridge_party_count=&sqlobs;

/* Reads the type of the case parties. The two columns needed do not use the
   passport/EID subqueries of FSC_PARTY_DIM_VIEW, which Oracle may otherwise run
   for every party, so the base table is read instead. Oracle allows 1000 values
   in one IN list; a longer list uses the original query on the view. */
%macro read_case_parties;
    %local bridge_party_numbers_sq;

    %if &bridge_party_count <= 1000 %then %do;

        proc sql noprint;
            select "'"||tranwrd(trim(party_number), "'", "''")||"'" into:
                bridge_party_numbers_sq separated by ',' from
                pgsql.tm_case_x_pty where cases_id="&cases_id";
            connect using corevw as oracle;
            create table case_parties as select * from connection to oracle(
                SELECT party_number as num, case when party_type_desc='C' then
                'ORGANIZATION' when party_type_desc='B' then 'ORGANIZATION' when
                party_type_desc='I' then 'INDIVIDUAL' else party_type_desc end
                as party_type_desc from core.fsc_party_dim where
                change_current_ind='Y' and party_number in
                (&bridge_party_numbers_sq));
            disconnect from oracle;
        quit;

    %end;
    %else %do;

        proc sql noprint;
            create table case_parties as select party_number as num,
                PARTY_TYPE_DESC from corevw.FSC_PARTY_DIM_VIEW where
                party_number in (&bridge_party_numbers);
        quit;

    %end;
%mend read_case_parties;

%if %symexist(bridge_party_numbers) %then %do;
    %read_case_parties;
%end;
%else %do;

proc sql noprint;
    create table case_parties ( num char(200), PARTY_TYPE_DESC char(200) );
quit;
%end;

data case_person(keep=num) case_company(keep=num);
    set case_parties;
    if PARTY_TYPE_DESC="INDIVIDUAL" then output case_person;
    else if PARTY_TYPE_DESC="ORGANIZATION" then output case_company;
run;

/* Get ALL accounts belonging to case parties */
%if %symexist(bridge_party_numbers) %then %do;

proc sql noprint;
    create table case_party_accounts as select distinct account_number as num
        from corevw.PARTY_ACCOUNT_BRIDGE_VIEW where party_number in
        (&bridge_party_numbers) and CHANGE_CURRENT_IND='Y';
quit;

proc append base=case_account data=case_party_accounts force;
run;

proc sort data=case_account nodupkey;
    by num;
run;
%end;
%lap(case accounts and parties);

/*tdc_contributing_object*/
/* proc sql noprint; */
/*     create table tdc_contributing_object as select */
/*         input(substr(a.contributing_object_id, find(a.contributing_object_id, */
/*         '_-') + 2), 15.) as transaction_key from pgsqla.tdc_contributing_object */
/*         a &query_002; */
/* quit; */
proc sql noprint;
    create table tdc_contributing_object as
 
        select a.transaction_key from AMLREPL.DIB_DORMANT_ACCOUNTS   a &query_002 AND a.vsd_trig_txn_flg = 1
    union
   
        select a.transaction_key from AMLREPL.DIB_TRANSACTIONS_PREP  a &query_002 AND a.vsd_trig_txn_flg = 1

    ;
quit;
%lap(contributing transactions);
/* MAPPING */
%put &rr_from_date;
%put &rr_to_date;
%if &rr_from_date ne . and &rr_to_date ne . %then %do;
    %let date_query=where datepart(a.transaction_dttm) between &rr_from_date and
        &rr_to_date;
%end;
%else %do;
    %let date_query= ;
%end;

%put &date_query;

libname DUSER oracle PATH="&AML_PATH" SCHEMA="&DB_AML_SCHEMA" connection=global
    authdomain="&AUTHDOMAIN_CORE" DBMAX_TEXT=32767 PRESERVE_NAMES=YES;
        
    %if &report_code eq AIFT or &report_code eq HRC or &report_code
                    eq ITR or &report_code eq PSTR or &report_code eq ECDDT or
                    &report_code eq STR %then %do;
                    proc sql;
                    connect using DUSER as oracle;
                     insert into DUSER.TEMP_TRANSACTION_KEYS select transaction_key from
        tdc_contributing_object;
                    quit;
        %end;
proc sql;
    connect using DUSER as oracle;
/*     insert into DUSER.TEMP_TRANSACTION_KEYS select transaction_key from */
/*         tdc_contributing_object; */
    create table x_transaction00 as select * from connection to oracle(SELECT
        a.transaction_key, a.transaction_reference_number as transactionnumber,
        a.transaction_is_suspicious, CASE WHEN a.internal_reference_number IS
        NOT NULL THEN a.internal_reference_number ELSE
        a.transaction_reference_number END AS internal_ref_number, a.agent_name,
        CASE WHEN a.transaction_location IS NOT NULL THEN a.transaction_location
        ELSE a.branch_name END AS transaction_location,
        a.transaction_description, a.transaction_dttm AS date_transaction,
        a.transaction_dttm, a.teller, a.authorized, CASE WHEN
        a.late_deposit_ind='Y' THEN 'Y' ELSE 'N' END AS late_deposit,
        a.posted_dttm AS date_posting, a.posted_dttm AS value_date,
        a.transmode_code AS transmode_code, case when a.type='CREDIT' then
        a.funds_code else 'FRACC' end as from_funds_code, case when
        a.type='DEBIT' then a.funds_code else 'FRACC' end as to_funds_code,
        a.from_balance as from_balance_amount, a.to_balance as
        to_balance_amount, '' AS transmode_desc, '' AS from_funds_desc, '' AS
        to_funds_desc, '' AS to_leg_type, '' AS from_leg_type, CASE WHEN
        a.type='DEBIT' THEN 'AE' ELSE a.country_code END AS FROM_COUNTRY, CASE
        WHEN a.type='CREDIT' THEN 'AE' ELSE a.country_code END AS TO_COUNTRY,
        a.currency_amount AS amount_local, a.currency_amount AS
        currency_amount_local, a.currency_amount_in_txn_ccy AS currency_amount,
        CASE WHEN a.type='DEBIT' AND a.transaction_currency_code <>'AED' THEN
        a.transaction_currency_code END AS to_foreign_currency_code, CASE WHEN
        a.type='DEBIT' AND a.transaction_currency_code <>'AED' THEN
        a.currency_amount_in_txn_ccy END AS to_foreign_amount, CASE WHEN
        a.type='DEBIT' AND a.currency_amount_in_txn_ccy > 0 AND
        a.transaction_currency_code <>'AED' THEN
        a.currency_amount/a.currency_amount_in_txn_ccy END AS
        to_foreign_exchange_rate, CASE WHEN a.type='CREDIT' AND
        a.transaction_currency_code <>'AED' THEN a.transaction_currency_code END
        AS from_foreign_currency_code, CASE WHEN a.type='CREDIT' AND
        a.transaction_currency_code <>'AED' THEN a.currency_amount_in_txn_ccy
        END AS from_foreign_amount, CASE WHEN a.type='CREDIT' AND
        a.currency_amount > 0 AND a.transaction_currency_code <>'AED' THEN
        a.currency_amount_in_txn_ccy/a.currency_amount END AS
        from_foreign_exchange_rate, a.branch_name, a.beneficiary_ext_party_key,
        a.executing_party_key, a.type, a.Credit, a.Debit, a.account_key,
        a.account_number, a.account_name, a.counter_entity_key,
        a.counter_entity_number, a.counter_entity_level_code,
        a.remitter_ext_party_key, a.secondary_account_key,
        a.primary_owner_party_key, a.transaction_cdi_code,
        a.transaction_cdi_desc, a.secondary_medium_desc, a.tertiary_medium_desc,
        a.mechanism_desc, a.transaction_status_key, a.associate_key,
        a.executing_party_number, a.executing_party_name,
        a.executing_ext_party_key, a.trans_type, a.counterparty_key, a.date_key,
        a.balance_amount, case when a.transaction_cdi_code='D' then 'Debit' when
        a.transaction_cdi_code='C' then 'Credit' end as transaction_direction,
        case when a.type='DEBIT' and a.executing_party_key !=-1 then
        a.executing_party_key when a.type='DEBIT' then a.primary_owner_party_key
        when a.type='CREDIT' and a.remitter_ext_party_key !=-1 then
        a.remitter_ext_party_key when a.type='CREDIT' and
        a.secondary_account_key !=-1 then a.secondary_owner_party_key when
        a.type='CREDIT' and a.executing_party_key !=-1 then
        a.executing_party_key else a.primary_owner_party_key end as
        FROM_PERSON_KEY, case when a.type='DEBIT' and a.executing_party_key !=-1
        then 'PTY' when a.type='DEBIT' then 'PTY' when a.type='CREDIT' and
        a.remitter_ext_party_key !=-1 then 'EXT' when a.type='CREDIT' and
        a.secondary_account_key !=-1 then 'PTY' when a.type='CREDIT' and
        a.executing_party_key !=-1 then 'PTY' when a.type='CREDIT' and
        a.primary_owner_party_key !=-1 then 'PTY' else 'NON' end as
        FROM_PERSON_LEVEL_CODE, case when a.type='DEBIT' then a.account_number
        else '' end as FROM_ACCOUNT_NUMBER, case when a.type='DEBIT' then
        a.account_key else 0 end as FROM_ACCOUNT_KEY, case when a.type='DEBIT'
        then 'ACC' else 'NON' end as FROM_ACCOUNT_LEVEL_CODE, case when
        a.type='DEBIT' then 'A' else CASE when
        a.counter_entity_level_code='PTYP' then 'P' when
        a.counter_entity_level_code='PTYC' then 'C' when
        a.counter_entity_level_code='EXTP' then 'P' when
        a.counter_entity_level_code='EXTC' then 'C' else 'A' END end as
        FROM_ACCOUNT_PERSON_TYPE, case when a.type='CREDIT' then 'A' ELSE CASE
        when a.counter_entity_level_code='PTYP' then 'P' when
        a.counter_entity_level_code='PTYC' then 'C' when
        a.counter_entity_level_code='EXTP' then 'P' when
        a.counter_entity_level_code='EXTC' then 'C' else 'A' END end as
        TO_ACCOUNT_PERSON_TYPE, case when a.type='CREDIT' and
        a.executing_party_key !=-1 then a.executing_party_key when
        a.type='CREDIT' then a.primary_owner_party_key when a.type='DEBIT' and
        a.beneficiary_ext_party_key !=-1 then a.beneficiary_ext_party_key when
        a.type='DEBIT' and a.secondary_account_key !=-1 then
        a.secondary_owner_party_key when a.type='DEBIT' and
        a.executing_party_key !=-1 then a.executing_party_key else
        a.primary_owner_party_key end as TO_PERSON_KEY, case when
        a.type='CREDIT' and a.executing_party_key !=-1 then 'PTY' when
        a.type='CREDIT' then 'PTY' when a.type='DEBIT' and
        a.beneficiary_ext_party_key !=-1 then 'EXT' when a.type='DEBIT' and
        a.secondary_account_key !=-1 then 'PTY' when a.type='DEBIT' and
        a.executing_party_key !=-1 then 'PTY' when a.type='DEBIT' and
        a.primary_owner_party_key !=-1 then 'PTY' else 'NON' end as
        TO_PERSON_LEVEL_CODE, case when a.type='CREDIT' then a.account_number
        else '' end as TO_ACCOUNT_NUMBER, case when a.type='CREDIT' then
        a.account_key else 0 end as TO_ACCOUNT_KEY, case when a.type='CREDIT'
        then 'ACC' else 'NON' end as TO_ACCOUNT_LEVEL_CODE ,
        a.TRANSACTION_STATUS , a.transaction_currency_code as currency_code ,
        a.transaction_currency_code as transaction_currency ,
        a.transaction_type_key as transaction_type_key ,a.primary_medium_desc as
        transaction_type FROM (SELECT fsc_cash_flow_fact.transaction_key,
        fsc_cash_flow_fact.transaction_is_suspicious,
        fsc_cash_flow_fact.internal_reference_number,
        fsc_cash_flow_fact.agent_name, fsc_cash_flow_fact.date_key,
        fsc_cash_flow_fact.balance_amount,
        fsc_cash_flow_fact.TRANSACTION_LOCATION as transaction_location ,
        fsc_cash_flow_fact.transaction_dttm,
        fsc_cash_flow_fact.late_deposit_ind, fsc_cash_flow_fact.posted_dttm as
        posted_dttm, fsc_cash_flow_fact.transaction_status_key,
        fsc_cash_flow_fact.currency_amount,
        fsc_cash_flow_fact.currency_amount_in_txn_ccy,
        fsc_cash_flow_fact.country_code as COUNTRY_CODE,
        fsc_cash_flow_fact.beneficiary_ext_party_key,
        fsc_cash_flow_fact.executing_party_key, fsc_cash_flow_fact.account_key,
        fsc_cash_flow_fact.remitter_ext_party_key,
        fsc_cash_flow_fact.secondary_account_key,
        fsc_cash_flow_fact.associate_key,
        fsc_cash_flow_fact.executing_ext_party_key,
        fsc_cash_flow_fact.transaction_type_key, fsc_cash_flow_fact.branch_key,
        fsc_cash_flow_fact.TRANSACTION_CURRENCY_CODE AS
        TRANSACTION_CURRENCY_CODE,
        fsc_transaction_dim.transaction_reference_number,
        fsc_transaction_dim.transaction_description,
        fsc_transaction_type_dim.transaction_cdi_code,
        fsc_transaction_type_dim.transaction_cdi_desc,
        fsc_transaction_type_dim.primary_medium_desc,
        fsc_transaction_type_dim.secondary_medium_desc,
        fsc_transaction_type_dim.transmode_code,
        fsc_transaction_type_dim.funds_code, fsc_cash_flow_fact.to_balance,
        fsc_cash_flow_fact.from_balance,
        fsc_transaction_type_dim.tertiary_medium_desc,
        fsc_transaction_type_dim.mechanism_desc,
        secondary_account_owner.party_key as secondary_owner_party_key,
        secondary_account_owner.party_number as secondary_owner_party_number,
        CASE fsc_transaction_type_dim.transaction_cdi_code WHEN 'C' THEN
        'CREDIT' WHEN 'D' THEN 'DEBIT' WHEN 'I' THEN 'Intermediate Wire' END AS
        type, CASE fsc_transaction_type_dim.transaction_cdi_code WHEN 'C' THEN
        fsc_cash_flow_fact.currency_amount WHEN 'I' THEN
        fsc_cash_flow_fact.currency_amount ELSE NULL END AS Credit, CASE
        fsc_transaction_type_dim.transaction_cdi_code WHEN 'D' THEN
        fsc_cash_flow_fact.currency_amount WHEN 'I' THEN
        fsc_cash_flow_fact.currency_amount ELSE NULL END AS Debit,
        fsc_party_dim.party_number AS executing_party_number,
        fsc_party_dim.party_name AS executing_party_name,
        fsc_branch_dim.branch_name, fsc_account_dim.account_number,
        fsc_account_dim.account_name, account_owner.party_key AS
        primary_owner_party_key, fsc_associate_dim.associate_name AS teller,
        authorized.associate_name AS authorized, CASE when
        fsc_cash_flow_fact.secondary_account_key <> -1 then
        fsc_cash_flow_fact.secondary_account_key else case WHEN
        fsc_transaction_type_dim.transaction_cdi_code='C' AND
        fsc_cash_flow_fact.remitter_ext_party_key <> -1 THEN
        fsc_cash_flow_fact.remitter_ext_party_key WHEN
        fsc_transaction_type_dim.transaction_cdi_code='D' AND
        fsc_cash_flow_fact.beneficiary_ext_party_key <> -1 THEN
        fsc_cash_flow_fact.beneficiary_ext_party_key WHEN
        fsc_cash_flow_fact.executing_party_key <> -1 THEN
        fsc_cash_flow_fact.executing_party_key else account_owner.party_key END
        END As counter_entity_key, CASE when
        fsc_cash_flow_fact.secondary_account_key <> -1 then
        fsc_account_dim_sec.account_number else case WHEN
        fsc_transaction_type_dim.transaction_cdi_code='C' AND
        fsc_cash_flow_fact.remitter_ext_party_key <> -1 THEN
        fsc_ext_rem_account_dim.external_party_number WHEN
        fsc_transaction_type_dim.transaction_cdi_code='D' AND
        fsc_cash_flow_fact.beneficiary_ext_party_key <> -1 THEN
        fsc_ext_benf_account_dim.external_party_number WHEN
        fsc_cash_flow_fact.executing_party_key <> -1 THEN
        fsc_party_dim.party_number else account_owner.party_number END END As
        counter_entity_number, CASE WHEN
        fsc_cash_flow_fact.secondary_account_key <> -1 THEN 'ACC' ELSE CASE WHEN
        fsc_transaction_type_dim.transaction_cdi_code='C' AND
        fsc_cash_flow_fact.remitter_ext_party_key <> -1
        /* AND fsc_ext_rem_account_dim.EXT_PARTY_TYPE_DESC='Organization' THEN 'EXTC' */
        AND fsc_ext_rem_account_dim.EXT_PARTY_TYPE_DESC='Organization' THEN
        'EXT' WHEN fsc_transaction_type_dim.transaction_cdi_code='C' AND
        fsc_cash_flow_fact.remitter_ext_party_key <> -1
        /* AND fsc_ext_rem_account_dim.EXT_PARTY_TYPE_DESC='Individual' THEN 'EXTP' */
        AND fsc_ext_rem_account_dim.EXT_PARTY_TYPE_DESC='Individual' THEN 'EXT'
        WHEN fsc_transaction_type_dim.transaction_cdi_code='C' AND
        fsc_cash_flow_fact.remitter_ext_party_key <> -1 THEN 'EXT' WHEN
        fsc_transaction_type_dim.transaction_cdi_code='D' AND
        fsc_cash_flow_fact.beneficiary_ext_party_key <> -1
        /* AND fsc_ext_benf_account_dim.EXT_PARTY_TYPE_DESC='Organization' THEN 'EXTC' */
        AND fsc_ext_benf_account_dim.EXT_PARTY_TYPE_DESC='Organization' THEN
        'EXT' WHEN fsc_transaction_type_dim.transaction_cdi_code='D' AND
        fsc_cash_flow_fact.beneficiary_ext_party_key <> -1
        /* AND fsc_ext_benf_account_dim.EXT_PARTY_TYPE_DESC='Individual' THEN 'EXTP' */
        AND fsc_ext_benf_account_dim.EXT_PARTY_TYPE_DESC='Individual' THEN 'EXT'
        WHEN fsc_transaction_type_dim.transaction_cdi_code='D' AND
        fsc_cash_flow_fact.beneficiary_ext_party_key <> -1 THEN 'EXT' WHEN
        fsc_cash_flow_fact.executing_party_key <> -1 THEN CASE
        fsc_party_dim.party_type_desc WHEN 'INDIVIDUAL' THEN 'PTYP' WHEN 'I'
        THEN 'PTYP' WHEN 'ORGANIZATION' THEN 'PTYC' WHEN 'B' THEN 'PTYC' WHEN
        'C' THEN 'PTYC' END ELSE CASE account_owner.party_type_desc WHEN
        'INDIVIDUAL' THEN 'PTYP' WHEN 'I' THEN 'PTYP' WHEN 'ORGANIZATION' THEN
        'PTYC' WHEN 'B' THEN 'PTYC' WHEN 'C' THEN 'PTYC' END END END AS
        counter_entity_level_code, -1 AS counterparty_key, -1 AS
        counterparty_int_ext_key, '' AS trans_type,
        fsc_transaction_status_dim.STATUS_DESC as transaction_status from
        "CORE"."TEMP_TRANSACTION_KEYS" transaction_keys inner join
        core.fsc_cash_flow_fact fsc_cash_flow_fact on
        transaction_keys.transaction_key=fsc_cash_flow_fact.transaction_key LEFT
        JOIN core.fsc_transaction_dim ON
        fsc_cash_flow_fact.transaction_key=fsc_transaction_dim.transaction_key
        LEFT JOIN core.fsc_account_dim ON
        fsc_cash_flow_fact.account_key=fsc_account_dim.account_key LEFT JOIN
        core.fsc_branch_dim ON
        fsc_cash_flow_fact.branch_key=fsc_branch_dim.branch_key LEFT JOIN
        core.fsc_transaction_status_dim ON
        fsc_cash_flow_fact.transaction_status_key=fsc_transaction_status_dim.transaction_status_key
        LEFT JOIN core.fsc_transaction_type_dim ON
        fsc_cash_flow_fact.transaction_type_key=fsc_transaction_type_dim.transaction_type_key
        LEFT JOIN core.fsc_associate_dim ON
        fsc_cash_flow_fact.associate_key=fsc_associate_dim.associate_key LEFT
        JOIN core.fsc_associate_dim authorized ON
        fsc_cash_flow_fact.associate_key=authorized.associate_key LEFT JOIN
        core.fsc_party_dim ON
        fsc_cash_flow_fact.executing_party_key=fsc_party_dim.party_key LEFT JOIN
        core.fsc_party_account_bridge ON
        fsc_account_dim.account_number=fsc_party_account_bridge.account_number
        AND fsc_party_account_bridge.role_key=1 AND
        fsc_party_account_bridge.change_current_ind='Y' LEFT JOIN
        core.fsc_party_dim account_owner ON
        fsc_party_account_bridge.party_number=account_owner.party_number AND
        account_owner.change_current_ind='Y' LEFT JOIN
        core.fsc_ext_party_account_dim fsc_ext_benf_account_dim ON
        fsc_cash_flow_fact.beneficiary_ext_party_key=fsc_ext_benf_account_dim.ext_party_account_key
        AND fsc_cash_flow_fact.beneficiary_ext_party_key <> -1 LEFT JOIN
        core.fsc_ext_party_account_dim fsc_ext_rem_account_dim ON
        fsc_cash_flow_fact.remitter_ext_party_key=fsc_ext_rem_account_dim.ext_party_account_key
        AND fsc_cash_flow_fact.remitter_ext_party_key <> -1 LEFT JOIN
        core.fsc_account_dim fsc_account_dim_sec ON
        fsc_cash_flow_fact.secondary_account_key=fsc_account_dim_sec.account_key
        LEFT JOIN core.fsc_party_account_bridge fsc_party_account_bridge_sec ON
        fsc_account_dim_sec.account_number=fsc_party_account_bridge_sec.account_number
        AND fsc_party_account_bridge_sec.role_key=1 AND
        fsc_party_account_bridge_sec.change_current_ind='Y' LEFT JOIN
        core.fsc_party_dim secondary_account_owner ON
        fsc_party_account_bridge_sec.party_number=secondary_account_owner.party_number
        AND secondary_account_owner.change_current_ind='Y'
        /*LEFT JOIN core.FSC_DATE_DIM ON
		fsc_cash_flow_fact.posted_date_key=FSC_DATE_DIM.date_key*/
        /*	LEFT JOIN core.FSC_COUNTRY_DIM ON
		fsc_cash_flow_fact.country_key=FSC_COUNTRY_DIM.country_key
		LEFT JOIN core.FSC_CURRENCY_DIM ON
		fsc_cash_flow_fact.TRANSACTION_CURRENCY_KEY=FSC_CURRENCY_DIM.CURRENCY_KEY*/
       
        UNION ALL SELECT fsc_cash_flow_fact.transaction_key,
        fsc_cash_flow_fact.transaction_is_suspicious,
        fsc_cash_flow_fact.internal_reference_number,
        fsc_cash_flow_fact.agent_name, fsc_cash_flow_fact.date_key,
        fsc_cash_flow_fact.balance_amount,
        fsc_cash_flow_fact.TRANSACTION_LOCATION as transaction_location ,
        fsc_cash_flow_fact.transaction_dttm,
        fsc_cash_flow_fact.late_deposit_ind, fsc_cash_flow_fact.posted_dttm as
        posted_dttm, fsc_cash_flow_fact.transaction_status_key,
        fsc_cash_flow_fact.currency_amount,
        fsc_cash_flow_fact.currency_amount_in_txn_ccy,
        fsc_cash_flow_fact.country_code as COUNTRY_CODE,
        fsc_cash_flow_fact.beneficiary_ext_party_key,
        fsc_cash_flow_fact.executing_party_key, fsc_cash_flow_fact.account_key,
        fsc_cash_flow_fact.remitter_ext_party_key,
        fsc_cash_flow_fact.secondary_account_key,
        fsc_cash_flow_fact.associate_key,
        fsc_cash_flow_fact.executing_ext_party_key,
        fsc_cash_flow_fact.transaction_type_key, fsc_cash_flow_fact.branch_key,
        fsc_cash_flow_fact.TRANSACTION_CURRENCY_CODE AS
        TRANSACTION_CURRENCY_CODE,
        fsc_transaction_dim.transaction_reference_number,
        fsc_transaction_dim.transaction_description,
        fsc_transaction_type_dim.transaction_cdi_code,
        fsc_transaction_type_dim.transaction_cdi_desc,
        fsc_transaction_type_dim.primary_medium_desc,
        fsc_transaction_type_dim.secondary_medium_desc,
        fsc_transaction_type_dim.transmode_code,
        fsc_transaction_type_dim.funds_code, fsc_cash_flow_fact.to_balance,
        fsc_cash_flow_fact.from_balance,
        fsc_transaction_type_dim.tertiary_medium_desc,
        fsc_transaction_type_dim.mechanism_desc,
        secondary_account_owner.party_key as secondary_owner_party_key,
        secondary_account_owner.party_number as secondary_owner_party_number,
        CASE fsc_transaction_type_dim.transaction_cdi_code WHEN 'C' THEN
        'CREDIT' WHEN 'D' THEN 'DEBIT' WHEN 'I' THEN 'Intermediate Wire' END AS
        type, CASE fsc_transaction_type_dim.transaction_cdi_code WHEN 'C' THEN
        fsc_cash_flow_fact.currency_amount WHEN 'I' THEN
        fsc_cash_flow_fact.currency_amount ELSE NULL END AS Credit, CASE
        fsc_transaction_type_dim.transaction_cdi_code WHEN 'D' THEN
        fsc_cash_flow_fact.currency_amount WHEN 'I' THEN
        fsc_cash_flow_fact.currency_amount ELSE NULL END AS Debit,
        fsc_party_dim.party_number AS executing_party_number,
        fsc_party_dim.party_name AS executing_party_name,
        fsc_branch_dim.branch_name, fsc_account_dim.account_number,
        fsc_account_dim.account_name, account_owner.party_key AS
        primary_owner_party_key, fsc_associate_dim.associate_name AS teller,
        authorized.associate_name AS authorized, CASE when
        fsc_cash_flow_fact.secondary_account_key <> -1 then
        fsc_cash_flow_fact.secondary_account_key else case WHEN
        fsc_transaction_type_dim.transaction_cdi_code='C' AND
        fsc_cash_flow_fact.remitter_ext_party_key <> -1 THEN
        fsc_cash_flow_fact.remitter_ext_party_key WHEN
        fsc_transaction_type_dim.transaction_cdi_code='D' AND
        fsc_cash_flow_fact.beneficiary_ext_party_key <> -1 THEN
        fsc_cash_flow_fact.beneficiary_ext_party_key WHEN
        fsc_cash_flow_fact.executing_party_key <> -1 THEN
        fsc_cash_flow_fact.executing_party_key else account_owner.party_key END
        END As counter_entity_key, CASE when
        fsc_cash_flow_fact.secondary_account_key <> -1 then
        fsc_account_dim_sec.account_number else case WHEN
        fsc_transaction_type_dim.transaction_cdi_code='C' AND
        fsc_cash_flow_fact.remitter_ext_party_key <> -1 THEN
        fsc_ext_rem_account_dim.external_party_number WHEN
        fsc_transaction_type_dim.transaction_cdi_code='D' AND
        fsc_cash_flow_fact.beneficiary_ext_party_key <> -1 THEN
        fsc_ext_benf_account_dim.external_party_number WHEN
        fsc_cash_flow_fact.executing_party_key <> -1 THEN
        fsc_party_dim.party_number else account_owner.party_number END END As
        counter_entity_number, CASE WHEN
        fsc_cash_flow_fact.secondary_account_key <> -1 THEN 'ACC' ELSE CASE WHEN
        fsc_transaction_type_dim.transaction_cdi_code='C' AND
        fsc_cash_flow_fact.remitter_ext_party_key <> -1

        AND fsc_ext_rem_account_dim.EXT_PARTY_TYPE_DESC='Organization' THEN
        'EXT' WHEN fsc_transaction_type_dim.transaction_cdi_code='C' AND
        fsc_cash_flow_fact.remitter_ext_party_key <> -1

        AND fsc_ext_rem_account_dim.EXT_PARTY_TYPE_DESC='Individual' THEN 'EXT'
        WHEN fsc_transaction_type_dim.transaction_cdi_code='C' AND
        fsc_cash_flow_fact.remitter_ext_party_key <> -1 THEN 'EXT' WHEN
        fsc_transaction_type_dim.transaction_cdi_code='D' AND
        fsc_cash_flow_fact.beneficiary_ext_party_key <> -1

        AND fsc_ext_benf_account_dim.EXT_PARTY_TYPE_DESC='Organization' THEN
        'EXT' WHEN fsc_transaction_type_dim.transaction_cdi_code='D' AND
        fsc_cash_flow_fact.beneficiary_ext_party_key <> -1

        AND fsc_ext_benf_account_dim.EXT_PARTY_TYPE_DESC='Individual' THEN 'EXT'
        WHEN fsc_transaction_type_dim.transaction_cdi_code='D' AND
        fsc_cash_flow_fact.beneficiary_ext_party_key <> -1 THEN 'EXT' WHEN
        fsc_cash_flow_fact.executing_party_key <> -1 THEN CASE
        fsc_party_dim.party_type_desc WHEN 'INDIVIDUAL' THEN 'PTYP' WHEN 'I'
        THEN 'PTYP' WHEN 'ORGANIZATION' THEN 'PTYC' WHEN 'B' THEN 'PTYC' WHEN
        'C' THEN 'PTYC' END ELSE CASE account_owner.party_type_desc WHEN
        'INDIVIDUAL' THEN 'PTYP' WHEN 'I' THEN 'PTYP' WHEN 'ORGANIZATION' THEN
        'PTYC' WHEN 'B' THEN 'PTYC' WHEN 'C' THEN 'PTYC' END END END AS
        counter_entity_level_code, -1 AS counterparty_key, -1 AS
        counterparty_int_ext_key, '' AS trans_type,
        fsc_transaction_status_dim.STATUS_DESC as transaction_status from
        "CORE"."TEMP_TRANSACTION_KEYS" transaction_keys inner join
        dibarchive.fsc_cash_flow_fact fsc_cash_flow_fact on
        transaction_keys.transaction_key=fsc_cash_flow_fact.transaction_key LEFT
        JOIN dibarchive.fsc_transaction_dim ON
        fsc_cash_flow_fact.transaction_key=fsc_transaction_dim.transaction_key
        LEFT JOIN core.fsc_account_dim ON
        fsc_cash_flow_fact.account_key=fsc_account_dim.account_key LEFT JOIN
        core.fsc_branch_dim ON
        fsc_cash_flow_fact.branch_key=fsc_branch_dim.branch_key LEFT JOIN
        core.fsc_transaction_status_dim ON
        fsc_cash_flow_fact.transaction_status_key=fsc_transaction_status_dim.transaction_status_key
        LEFT JOIN core.fsc_transaction_type_dim ON
        fsc_cash_flow_fact.transaction_type_key=fsc_transaction_type_dim.transaction_type_key
        LEFT JOIN core.fsc_associate_dim ON
        fsc_cash_flow_fact.associate_key=fsc_associate_dim.associate_key LEFT
        JOIN core.fsc_associate_dim authorized ON
        fsc_cash_flow_fact.associate_key=authorized.associate_key LEFT JOIN
        core.fsc_party_dim ON
        fsc_cash_flow_fact.executing_party_key=fsc_party_dim.party_key LEFT JOIN
        core.fsc_party_account_bridge ON
        fsc_account_dim.account_number=fsc_party_account_bridge.account_number
        AND fsc_party_account_bridge.role_key=1 AND
        fsc_party_account_bridge.change_current_ind='Y' LEFT JOIN
        core.fsc_party_dim account_owner ON
        fsc_party_account_bridge.party_number=account_owner.party_number AND
        account_owner.change_current_ind='Y' LEFT JOIN
        core.fsc_ext_party_account_dim fsc_ext_benf_account_dim ON
        fsc_cash_flow_fact.beneficiary_ext_party_key=fsc_ext_benf_account_dim.ext_party_account_key
        AND fsc_cash_flow_fact.beneficiary_ext_party_key <> -1 LEFT JOIN
        core.fsc_ext_party_account_dim fsc_ext_rem_account_dim ON
        fsc_cash_flow_fact.remitter_ext_party_key=fsc_ext_rem_account_dim.ext_party_account_key
        AND fsc_cash_flow_fact.remitter_ext_party_key <> -1 LEFT JOIN
        core.fsc_account_dim fsc_account_dim_sec ON
        fsc_cash_flow_fact.secondary_account_key=fsc_account_dim_sec.account_key
        LEFT JOIN core.fsc_party_account_bridge fsc_party_account_bridge_sec ON
        fsc_account_dim_sec.account_number=fsc_party_account_bridge_sec.account_number
        AND fsc_party_account_bridge_sec.role_key=1 AND
        fsc_party_account_bridge_sec.change_current_ind='Y' LEFT JOIN
        core.fsc_party_dim secondary_account_owner ON
        fsc_party_account_bridge_sec.party_number=secondary_account_owner.party_number
        AND secondary_account_owner.change_current_ind='Y'
        
        ) a);
    disconnect from oracle;
quit;
%lap(transactions query);

libname DUSER clear;

proc sql noprint;
    create table x_transaction0 as select a.* , uuidgen() as relationship_id ,
        uuidgen() as sar_transaction_id , 1 as version , "&report_id" as
        rr_report_id from x_transaction00 as a &date_query;
quit;

data x_transaction0;
    set x_transaction0;

    if to_account_key eq 0 and from_account_key ne 0 and
        (counter_entity_level_code eq 'ACC' or counter_entity_level_code eq
        'EXT') then do;
        to_account_key=counter_entity_key;
        to_account_number=counter_entity_number;
        to_account_level_code=counter_entity_level_code;
    end;
    else if from_account_key eq 0 and to_account_key ne 0 and
        (counter_entity_level_code eq 'ACC' or counter_entity_level_code eq
        'EXT') then do;
        from_account_key=counter_entity_key;
        from_account_number=counter_entity_number;
        from_account_level_code=counter_entity_level_code;
    end;

    if type eq 'CREDIT' then do;

        if counter_entity_level_code eq 'PTYP' or counter_entity_level_code eq
            'EXTP' then do;
            from_person_number=counter_entity_number;
        end;
        else if counter_entity_level_code eq 'PTYC' OR counter_entity_level_code
            eq 'EXTC' then do;
            from_company_number=counter_entity_number;
        end;
    end;
    else if type eq 'DEBIT' then do;

        if counter_entity_level_code eq 'PTYP' OR counter_entity_level_code eq
            'EXTP' then do;
            to_person_number=counter_entity_number;
        end;
        else if counter_entity_level_code eq'PTYC' OR counter_entity_level_code
            eq 'EXTC' then do;
            to_company_number=counter_entity_number;
        end;
    end;
    output;
run;

/* 3.A.1 ADD COUNTERPARTY TO ENTITIES */
DATA c_party c_company c_x_party c_account;
    set x_transaction0;
    keep num;
    num=counter_entity_number;

    if counter_entity_level_code="PTYP" then do;
        output c_party;
    end;
    else if counter_entity_level_code="PTYC" then do;
        output c_company;
    end;
    else if counter_entity_level_code="EXT" OR counter_entity_level_code eq
        'EXTP' OR counter_entity_level_code eq 'EXTC' then do;
        output c_x_party;
    end;
    else if counter_entity_level_code="ACC" then do;
        output c_account;
    end;
    num=from_account_number;

    if from_account_level_code="ACC" then do;
        output c_account;
    end;
    num=to_account_number;

    if to_account_level_code="ACC" then do;
        output c_account;
    end;
    /* 	num=executing_party_number; */
    /*  */
    /* 	if executing_party_key ne -1 then do; */
    /* 		output c_party; */
    /* 	end; */
run;

/* Create c_account */
%let bridge_account_numbers="blank";

proc sql;
    select quote(trim(account_number)) into: bridge_account_numbers separated by
        ',' from pgsql.tm_case_x_acc where cases_id="&cases_id";
quit;

%put bridge_account_numbers;

%if &bridge_account_numbers eq "blank" %then %do;
    %let account_join=1=2;
%end;
%else %do;
    %let account_join=CHANGE_CURRENT_IND='Y' and ACCOUNT_NUMBER in
        (&bridge_account_numbers);
%end;

proc sql noprint;
    create table a_account as select account_number as num from
        COREVW.FSC_ACCOUNT_DIM_VIEW where &account_join;
quit;

proc append base=c_account data=a_account force;
    /* Add all persons and companies */

/*%let bridge_party_numbers="blank";*/
proc append base=c_account data=case_account force;

/*proc sql;
select quote(trim(party_number)) into: bridge_party_numbers separated by ','
from pgsql.tm_case_x_pty
where cases_id="&cases_id";
quit;

%put bridge_party_numbers;

%if &bridge_party_numbers eq "blank" %then %do;
%let party_join=1=2;
%end;
%else %do;
%let party_join=CHANGE_CURRENT_IND='Y' and PARTY_NUMBER
in (&bridge_party_numbers);
%end;*/
/* Same rows as case_parties, which was read above for the same party numbers */
data a_person_company;
    set case_parties;
run;

/* Add all persons */
proc sql noprint;
    create table a_person as select A.num as num from a_person_company as A
        where A.PARTY_TYPE_DESC="INDIVIDUAL";
quit;

proc append base=c_party data=a_person force;

/* Add all companies */
proc sql noprint;
    create table a_company as select A.num as num from a_person_company as A
        where A.PARTY_TYPE_DESC="ORGANIZATION";
quit;

proc append base=c_company data=a_company force;

/* Sort Data in Tables */
PROC SORT DATA=c_party NODUPKEY;
    BY num;
RUN;

PROC SORT DATA=c_company NODUPKEY;
    BY num;
RUN;

PROC SORT DATA=c_x_party NODUPKEY;
    BY num;
RUN;

PROC SORT DATA=c_account NODUPKEY;
    BY num;
RUN;

/* Check account exist */
%let dsid=%sysfunc(open(c_account));
%let nobs=%sysfunc(attrn(&dsid, nlobs));
%let dsid=%sysfunc(close(&dsid));
libname DUSER oracle PATH="&AML_PATH" SCHEMA="&DB_AML_SCHEMA" connection=global
    authdomain="&AUTHDOMAIN_CORE" DBMAX_TEXT=32767 PRESERVE_NAMES=YES;

proc sql;
    connect using DUSER as oracle;
    insert into DUSER.ACCOUNT_NUMBERS select num from c_account;
    create table x_account00 as select * from connection to oracle(SELECT 'True'
        as MY_CLIENT, FSC_ACCOUNT_DIM.ACCOUNT_PRIMARY_BRANCH_NAME AS
        BRANCH_NAME, FSC_ACCOUNT_DIM.ACCOUNT_PRIMARY_BRANCH_NAME AS BRANCH,
        FSC_PARTY_DIM.PARTY_KEY AS PERSON1_KEY, FSC_PARTY_DIM.PARTY_NUMBER AS
        PERSON1_NUMBER, FSC_ACCOUNT_DIM.account_key AS ACCOUNT_KEY,
        FSC_ACCOUNT_DIM.CHANGE_BEGIN_DATE AS CHANGE_BEGIN_DATE, CASE when
        FSC_ACCOUNT_DIM.account_currency_code='UNK' then null else
        FSC_ACCOUNT_DIM.account_currency_code end as CURRENCY_CODE,
        FSC_ACCOUNT_DIM.ACCOUNT_NAME AS ACCOUNT_NAME,
        FSC_ACCOUNT_DIM.ACCOUNT_OPEN_DATE AS OPENED,
        FSC_ACCOUNT_DIM.ACCOUNT_CLOSE_DATE AS CLOSED, CASE WHEN
        TRIM(FSC_ACCOUNT_DIM.non_banking_institution)='N' THEN 'False' WHEN
        TRIM(FSC_ACCOUNT_DIM.non_banking_institution)='0' THEN 'False' WHEN
        TRIM(FSC_ACCOUNT_DIM.non_banking_institution)='Y' THEN 'True' WHEN
        TRIM(FSC_ACCOUNT_DIM.non_banking_institution)='1' THEN 'True' ELSE
        'True' END AS NON_BANKING_INSTITUTION, FSC_ACCOUNT_DIM.ACCOUNT_NAME AS
        BENEFICIARY, FSC_ACCOUNT_DIM.iban AS IBAN,
        /*FSC_PARTY_ACCOUNT_BRIDGE.party_number AS CLIENT_NUMBER,*/ SUBSTR (
        FSC_PARTY_ACCOUNT_BRIDGE.party_number,1,30) AS CLIENT_NUMBER,
        FSC_ACCOUNT_DIM.goaml_account_status_desc AS STATUS_CODE,
        /* 'A' AS STATUS_CODE, */ 'بنك دبي الإسلامي' AS INSTITUTION_NAME, 'DIB'
        AS INSTITUTION_CODE, 'DUIBAEADXXX' AS SWIFT, 'ACC' AS
        ACCOUNT_LEVEL_CODE, 'AE' AS INSTITUTION_COUNTRY,
        FSC_ACCOUNT_DIM.BENEFICIARY_COMMENT AS BENEFICIARY_COMMENT,
        FSC_ACCOUNT_DIM.ACCOUNT_NUMBER AS ACCOUNT,
        FSC_ACCOUNT_DIM.LINE_OF_BUSINESS_NAME AS LINE_OF_BUSINESS_NAME,
        FSC_ACCOUNT_DIM.ACCOUNT_CURRENCY_NAME AS ACCOUNT_CURRENCY_NAME,
        FSC_ACCOUNT_DIM.ACCOUNT_REGISTRATION_TYPE_DESC AS
        ACCOUNT_REGISTRATION_TYPE_DESC,
        FSC_ACCOUNT_DIM.ACCOUNT_REGISTRATION_NAME AS ACCOUNT_REGISTRATION_NAME,
        FSC_ACCOUNT_DIM.ALTERNATE_NAME AS ALTERNATE_NAME,
        FSC_ACCOUNT_DIM.ACCOUNT_STATUS_DESC AS ACCOUNT_STATUS_DESC,
        FSC_ACCOUNT_DIM.DORMANT_IND AS DORMANT_IND,
        FSC_ACCOUNT_DIM.PRODUCT_LINE_NAME AS PRODUCT_LINE_NAME,
        FSC_ACCOUNT_DIM.PRODUCT_CATEGORY_NAME AS PRODUCT_CATEGORY_NAME,
        FSC_ACCOUNT_DIM.PRODUCT_TYPE_NAME AS PRODUCT_TYPE_NAME,
        FSC_ACCOUNT_DIM.PRODUCT_NAME AS PRODUCT_NAME,
        FSC_ACCOUNT_DIM.PRODUCT_NUMBER AS PRODUCT_NUMBER,
        FSC_ACCOUNT_DIM.ACCOUNT_TAX_ID AS ACCOUNT_TAX_ID,
        FSC_ACCOUNT_DIM.ACCOUNT_TAX_ID_TYPE_CODE AS ACCOUNT_TAX_ID_TYPE_CODE,
        FSC_ACCOUNT_DIM.ACCOUNT_TAX_STATE_CODE AS ACCOUNT_TAX_STATE_CODE,
        FSC_ACCOUNT_DIM.CURRENCY_BASED_ACCOUNT_IND AS
        CURRENCY_BASED_ACCOUNT_IND, FSC_ACCOUNT_DIM.MATURITY_DATE AS
        MATURITY_DATE, FSC_ACCOUNT_DIM.ORIGINAL_LOAN_AMOUNT AS
        ORIGINAL_LOAN_AMOUNT, FSC_ACCOUNT_DIM.COLLATERAL_TYPE_CODE AS
        COLLATERAL_TYPE_CODE, FSC_ACCOUNT_DIM.COLLATERAL_TYPE_DESC AS
        COLLATERAL_TYPE_DESC, FSC_ACCOUNT_DIM.INSURED_AMOUNT AS INSURED_AMOUNT,
        FSC_ACCOUNT_DIM.EMPLOYEE_IND AS EMPLOYEE_IND,
        FSC_ACCOUNT_DIM.LETTER_OF_CREDIT_ONFILE_IND AS
        LETTER_OF_CREDIT_ONFILE_IND, FSC_ACCOUNT_DIM.CASH_INTENSIVE_BUSINESS_IND
        AS CASH_INTENSIVE_BUSINESS_IND, FSC_ACCOUNT_DIM.TRADE_FINANCE_IND AS
        TRADE_FINANCE_IND, FSC_ACCOUNT_DIM.CHANGE_END_DATE AS CHANGE_END_DATE,
        FSC_ACCOUNT_DIM.CHANGE_CURRENT_IND AS CHANGE_CURRENT_IND,
        FSC_ACCOUNT_DIM.OPENED_BY_PARTY_NUMBER AS OPENED_BY_PARTY_NUMBER,
        FSC_ACCOUNT_DIM.OPENED_BY_PARTY_NAME AS OPENED_BY_PARTY_NAME,
        FSC_ACCOUNT_DIM.OPENED_BY_PARTY_TITLE AS OPENED_BY_PARTY_TITLE, CASE
        FSC_PARTY_DIM.PARTY_TYPE_DESC WHEN 'INDIVIDUAL' THEN 'P' WHEN 'I' THEN
        'P' WHEN 'ORGANIZATION' THEN 'C' WHEN 'C' THEN 'C' WHEN 'B' THEN 'C'
        ELSE '-' END AS OWNER_TYPE, FSC_PARTY_DIM.party_name AS COMPANY_NAME,
        FSC_ACCOUNT_DIM.goaml_account_type_desc as PERSONAL_ACCOUNT_TYPE,
        /* 'A'as PERSONAL_ACCOUNT_TYPE, */
        FSC_ACCOUNT_DIM.goaml_account_type_desc as account_type_desc,
        /* 'A'as account_type_desc, */
        COALESCE(FSC_PARTY_ACCOUNT_BRIDGE.role_desc, '-') AS ROLE_ID from
        "CORE"."ACCOUNT_NUMBERS" account_numbers join core.FSC_ACCOUNT_DIM
        FSC_ACCOUNT_DIM on FSC_ACCOUNT_DIM.account_number=account_numbers.num
        and FSC_ACCOUNT_DIM.change_current_ind='Y' LEFT JOIN
        CORE.FSC_PARTY_ACCOUNT_BRIDGE FSC_PARTY_ACCOUNT_BRIDGE ON
        FSC_ACCOUNT_DIM.account_number=FSC_PARTY_ACCOUNT_BRIDGE.account_number
        AND ROLE_KEY=1 AND FSC_PARTY_ACCOUNT_BRIDGE.CHANGE_CURRENT_IND='Y' LEFT
        JOIN CORE.FSC_PARTY_DIM FSC_PARTY_DIM ON
        FSC_PARTY_ACCOUNT_BRIDGE.party_number=FSC_PARTY_DIM.party_number AND
        FSC_PARTY_DIM.CHANGE_CURRENT_IND='Y');
    disconnect from oracle;
quit;
%lap(accounts query);

libname DUSER clear;

proc sql;
    create table x_account0 as select b.BRANCH_NAME as branch_name,
        /*,b.BRANCH_ADDRESS as branch_address
	,b.BRANCH_CITY as branch_city
	,b.BRANCH_STATE as branch_state*/
        b.branch as branch, b.account as account ,b.personal_account_type as
        personal_account_type , b.person1_key as person1_key , b.person1_number
        as person1_number , b.person1_number as party_number , b.account_key as
        account_key , b.currency_code as currency_code , b.account_name as
        account_name , b.opened as opened , b.closed as closed
        /*, case b.non_banking_institution when 'true' then 'True'
	when 'false' then 'False'
	end as non_bank_institution*/
        , b.non_banking_institution as non_bank_institution , b.beneficiary as
        beneficiary , b.iban as iban , b.client_number as client_number ,
        b.status_code as status_code
        /*,b.balance as balance
	,b.date_balance as date_balance*/ ,
        b.institution_name as institution_name , b.institution_code as
        institution_code , b.swift as swift , b.account_level_code as
        account_level_code , b.owner_type , 'PAH' as role_id , 'True' as
        myclient length=5 , '' as company_id , '' as reason , '' as significance
        , uuidgen() as relationship_id , ACCOUNT_TYPE_DESC as account_type_desc
        , uuidgen() as sar_account_id , 1 as version , "&report_id" as
        rr_report_id from x_account00 b;
quit;

proc sort data=x_account0 out=x_account0 nodupkey;
    by account;
run;

data x_account2;
    /* without company_id */
    set x_account0(keep=institution_name institution_code swift branch account
        personal_account_type reason currency_code account_name opened closed
        non_bank_institution beneficiary iban status_code client_number
        /* balance*/ significance relationship_id person1_number owner_type
        myclient /*date_balance */ branch_name
        /*branch_address branch_city branch_state*/ sar_account_id rr_report_id
        version);
run;

DATA c_party_owners c_company_owners;
    set X_ACCOUNT0;
    keep num;
    num=person1_number;

    if owner_type="P" then do;
        output c_party_owners;
    end;
    else if owner_type="C" then do;
        output c_company_owners;
    end;
run;

proc append base=c_party data=c_party_owners force;

proc append base=c_company data=c_company_owners force;

PROC SORT DATA=c_party NODUPKEY;
    BY num;
RUN;

PROC SORT DATA=c_company NODUPKEY;
    BY num;
RUN;

%global account_numbers;
%let account_numbers="blank";

proc sql noprint;
    select quote(trim(account)) into: account_numbers separated by ',' from
        X_ACCOUNT0;
quit;

%if &account_numbers ^="blank" %then %do;
    %let query_004=where b.account_number in (&account_numbers);
%end;
%else %do;
    %let query_004=where 1=2;
%end;

/* Signatories of the accounts. The party is only needed for its type, so the base
   table is joined instead of FSC_PARTY_DIM_VIEW: a join to the view also runs its
   passport/EID subqueries, which Oracle may do for every party. Oracle allows
   1000 values in one IN list; a longer list uses the original query on the view. */
%macro read_signatories;
    %local account_count account_numbers_sq;

    proc sql noprint;
        select count(*) into: account_count trimmed from X_ACCOUNT0;
    quit;

    %if &account_count <= 1000 %then %do;
        %let account_numbers_sq='blank';

        proc sql;
            select "'"||tranwrd(trim(account), "'", "''")||"'" into:
                account_numbers_sq separated by ',' from X_ACCOUNT0;
            connect using corevw as oracle;
            create table allSigOwne0 as select '' as company_cif,
                ACCOUNT_NUMBER, PARTY_NUMBER, ROLE_DESC AS role_ID from
                connection to oracle(SELECT b.account_number, b.party_number,
                b.role_desc from COREVW.PARTY_ACCOUNT_BRIDGE_VIEW b inner join
                core.fsc_party_dim p on b.party_number=p.party_number and
                p.change_current_ind='Y' where b.account_number in
                (&account_numbers_sq) AND p.party_type_desc in ('I',
                'INDIVIDUAL') AND b.change_current_ind='Y');
            disconnect from oracle;
        quit;

    %end;
    %else %do;

        proc sql print;
            create table allSigOwne0 as select '' as company_cif,
                b.Account_number, b.party_number, b.ROLE_DESC AS role_ID from
                COREVW.PARTY_ACCOUNT_BRIDGE_VIEW b inner join
                corevw.fsc_party_dim_view p on b.party_number=p.party_number
                where b.account_number in (&account_numbers) AND
                p.party_type_desc='INDIVIDUAL' AND b.change_current_ind='Y';
        quit;

    %end;
%mend read_signatories;

%read_signatories;
%lap(signatories);

proc sql;
    create table allSigOwner as select a.company_cif,
        /*a.party_key,*/a.Account_number, a.party_number, a.role_ID,
        b.relationship_id as account_relationship_id from allSigOwne0 a join
        X_ACCOUNT0 b on a.account_number=b.account;
quit;

DATA c_partySig;
    set allSigOwner;
    keep num;
    num=party_number;
    output c_partySig;
run;

proc append base=c_party data=c_partySig force;
    /* 3.D. GET COMPANIES */

/*proc sql;
create table case_party_numbers as select trim(party_number) as num from
pgsql.tm_case_x_pty where cases_id="&cases_id";
quit;
 */
proc append base=c_company data=case_company force;
run;

PROC SORT DATA=c_company NODUPKEY;
    BY num;
RUN;

libname DUSER oracle PATH="&AML_PATH" SCHEMA="&DB_AML_SCHEMA" connection=global
    authdomain="&AUTHDOMAIN_CORE" DBMAX_TEXT=32767 PRESERVE_NAMES=YES;

proc sql;
    connect using DUSER as oracle;
    insert into DUSER.COMPANY_NUMBERS select num from c_company;
    create table x_company00 as select * from connection to oracle(SELECT
        FSC_PARTY_DIM.PARTY_KEY as party_key, FSC_PARTY_DIM.PARTY_NUMBER as
        party_number, case when FSC_PARTY_DIM.PARTY_TYPE_DESC='C' then
        'ORGANIZATION' when FSC_PARTY_DIM.PARTY_TYPE_DESC='B' then
        'ORGANIZATION' when FSC_PARTY_DIM.PARTY_TYPE_DESC='I' then 'INDIVIDUAL'
        else FSC_PARTY_DIM.PARTY_TYPE_DESC end as party_type_desc, 'True' as
        my_client, FSC_PARTY_DIM.PARTY_TAX_ID AS tax_number,
        /*FSC_PARTY_DIM.email_address_1 AS email_address_1,
		FSC_PARTY_DIM.email_address_2 AS email_address_2,
		FSC_PARTY_DIM.email_address_3 AS email_address_3,*/
        FSC_PARTY_DIM.email_address AS email,
        /*FSC_PARTY_DIM.full_name_frn as full_name_frn,*/
        FSC_PARTY_DIM.PARTY_NAME as full_name,
        coalesce(fsc_party_dim.party_first_name,
        substr(fsc_party_dim.party_name, 1, instr(fsc_party_dim.party_name, ' ')
        - 1)) AS first_name, coalesce(fsc_party_dim.party_last_name,
        substr(fsc_party_dim.party_name, instr(fsc_party_dim.party_name, ' ') +
        1)) AS last_name,
        trim(REGEXP_REPLACE(REGEXP_REPLACE(FSC_PARTY_DIM.PARTY_MIDDLE_NAME,
        '^[\s\r\nـ-]+|[\s\r\nـ-]+$', ''), 'ـ|-', '')) AS arabic_name,
        /*fsc_party_dim.PARTY_MIDDLE_NAME as middle_name,*/
        FSC_PARTY_DIM.PARTY_ALIAS as alias, /*FSC_PARTY_DIM.SSN as ssn,*/
        FSC_PARTY_DIM.PARTY_TAX_ID_TYPE_CODE as ssn, CASE WHEN
        FSC_PARTY_DIM.party_gender IN ('M', 'F') THEN FSC_PARTY_DIM.party_gender
        ELSE '-' END AS gender, fsc_party_dim.PARTY_DATE_OF_BIRTH as birthdate,
        FSC_PARTY_DIM.citizenship_country_code as nationality1,
        FSC_PARTY_DIM.citizenship_country_code_2 as nationality2,
        FSC_PARTY_DIM.citizenship_country_code_3 as nationality3,
        FSC_PARTY_DIM.residence_country_code as residence,
        /*FSC_PARTY_DIM.residence_since as residence_since,*/
        FSC_PARTY_DIM.occupation_desc AS occupation, CASE WHEN
        FSC_PARTY_DIM.politically_exposed_person_ind='Y' OR
        FSC_PARTY_DIM.politically_exposed_person_ind='N' THEN
        FSC_PARTY_DIM.politically_exposed_person_ind ELSE 'N' END as
        TAX_REG_NUMBER,
        trim(REGEXP_REPLACE(REGEXP_REPLACE(FSC_PARTY_DIM.employer_name,
        '^[\s\r\nـ-]+|[\s\r\nـ-]+$', ''), 'ـ|-', '')) AS EMPLOYER_NAME, CASE
        WHEN FSC_PARTY_DIM.party_deceased_ind IN ('1', '0', 'Y', 'N') THEN CASE
        WHEN FSC_PARTY_DIM.party_deceased_ind IN ('1', 'Y') THEN 'True' ELSE
        'False' END ELSE NULL END AS deceased, FSC_PARTY_DIM.party_deceased_date
        AS date_deceased, FSC_PARTY_DIM.party_place_of_birth AS birth_place,
        FSC_PARTY_DIM.PARTY_MOTHERS_NAME AS mothers_name,
        FSC_PARTY_DIM.party_prefix AS prefix, FSC_PARTY_DIM.party_title AS
        title, FSC_PARTY_DIM.source_of_wealth AS source_of_wealth,
        /*CASE
		WHEN FSC_PARTY_DIM.is_protected = 'Y' THEN 'True'
		WHEN FSC_PARTY_DIM.is_protected = 'F'  THEN 'False'
		ELSE NULL
		END as is_protected,*/
        /*FSC_PARTY_DIM.ID_NUMBER as id_number,*/
        FSC_PARTY_DIM.PARTY_IDENTIFICATION_ID as id_number,
        /*CASE WHEN FSC_PARTY_DIM.COUNTRY_OF_BIRTH = '-1' THEN NULL else FSC_PARTY_DIM.COUNTRY_OF_BIRTH end as country_of_birth,*/
        /* Companies */ FSC_PARTY_DIM.party_name as name,
        FSC_PARTY_DIM.doing_business_as_name as commercial_name,
        FSC_PARTY_DIM.incorporation_legal_form_type as incorporation_legal_form,
        /* '' as incorporation_legal_form, */
        /*FSC_PARTY_DIM.party_identification_id AS incorporation_number,*/
        coinc.identification_number AS incorporation_number,
        FSC_PARTY_DIM.industry_desc AS business,
        /*FSC_PARTY_DIM.entity_status AS entity_status,
		FSC_PARTY_DIM.entity_status_date AS entity_status_date,*/
        /*FSC_PARTY_DIM.url_1 AS url_1,
		FSC_PARTY_DIM.url_2 AS url_2,
		FSC_PARTY_DIM.url_3 AS url_3,*/
        FSC_PARTY_DIM.url AS url, FSC_PARTY_DIM.org_state_of_business_name AS
        incorporation_state, coalesce
        (FSC_PARTY_DIM.org_country_of_business_code,
        FSC_PARTY_DIM.citizenship_country_code, null)
        incorporation_country_code, /* 'AE' AS incorporation_country_code, */
        /*FSC_PARTY_DIM.org_country_of_business_code as incorporation_country_code,*/
        FSC_PARTY_DIM.PARTY_DATE_OF_BIRTH as incorporation_date, CASE WHEN
        FSC_PARTY_DIM.business_closed=1 THEN 'True' WHEN
        FSC_PARTY_DIM.business_closed=0 THEN 'False' ELSE NULL END AS
        business_closed, FSC_PARTY_DIM.business_closed_date AS
        date_business_closed, FSC_PARTY_DIM.CHANGE_BEGIN_DATE as
        change_begin_date, FSC_PARTY_DIM.CHANGE_END_DATE as change_end_date,
        FSC_PARTY_DIM.CHANGE_CURRENT_IND as change_current_ind,
        passport.identification_number as PASSPORT_NUMBER,
        passport.issue_country as PASSPORT_COUNTRY from "CORE"."COMPANY_NUMBERS"
        company_numbers join core.fsc_party_dim fsc_party_dim on
        company_numbers.num=fsc_party_dim.party_number and
        FSC_PARTY_DIM.CHANGE_CURRENT_IND='Y' left join (select
        PRIMARY_ENTITY_NUMBER as party_number, PARTY_IDENT_NUMBER AS
        identification_number, issue_country from core.FSC_PARTY_IDENT_DIM where
        identification_type='PASSP') passport on
        passport.party_number=FSC_PARTY_DIM.party_number
        /* Incorporation number, latest COINC record per company */
        left join ( select PRIMARY_ENTITY_NUMBER as party_number,
        IDENTIFICATION_NUMBER AS identification_number, ROW_NUMBER() over
        (partition by PRIMARY_ENTITY_NUMBER order by issue_date desc nulls last)
        as rn from core.fsc_party_ident_dim where identification_type in
        ('COINC') and PRIMARY_ENTITY_NUMBER in (select num from
        "CORE"."COMPANY_NUMBERS") ) coinc on
        coinc.party_number=FSC_PARTY_DIM.party_number and coinc.rn=1 );
    disconnect from oracle;
quit;
%lap(companies query);

libname duser clear;

/* MAPPING */
proc sql noprint;
    create table x_company0 as select item.party_key as party_key , item.name as
        name , item.name as commercial_name , item.party_number as cif ,
        item.change_begin_date as change_begin_date
        /* ,item.org_country_of_business_code as org_country_of_business_code
	*/,
        item.business as business , item.tax_number as tax_number ,
        item.tax_reg_number as tax_reg_number , item.birthdate as
        incorporation_date , item.email as email , item.business_closed as
        business_closed , item.date_business_closed as business_closed_date ,
        item.url as url , item.incorporation_legal_form as
        incorporation_legal_form , item.party_number as party_number ,
        item.incorporation_number as incorporation_number , 'True' as myclient
        length=5 , item.incorporation_state as incorporation_state ,
        item.incorporation_country_code as incorporation_country_code , '' as
        reason , '' as significance , uuidgen() as relationship_id , uuidgen()
        as sar_company_id , 1 as version , "&report_id" as rr_report_id from
        x_company00 item;
quit;

data x_company;
    set x_company0(keep=name cif incorporation_country_code business reason
        tax_number tax_reg_number incorporation_date email business_closed
        business_closed_date url incorporation_legal_form commercial_name
        incorporation_number incorporation_state significance relationship_id
        rr_report_id sar_company_id version myclient);
    created_at_dttm=&starttime;
    last_updated_at_dttm=&starttime;
run;

%if %sysfunc(exist(x_company0)) %then %do;
    %create_sar_company_added_data;
    %lap(company added data);

    /*proc append base=x_phone_number data=sar_company_telephone force;*/
    /*	proc append base=x_address data=sar_company_address force;*/
%end;

/* Get UBOs */

/* Read only the association rows of these companies. Joining x_company0 straight
   to the Oracle view makes SAS download the whole view first. The work table keeps
   the name of the view so that the query below resolves its columns exactly as before.
   Oracle allows 1000 values in one IN list; beyond that the whole view is copied,
   which is what the join did before. */
%let ubo_company_numbers="blank";
%let ubo_company_count=0;

proc sql noprint;
    select count(distinct party_number) into: ubo_company_count trimmed from
        x_company0;
quit;

%if &ubo_company_count <= 1000 %then %do;

proc sql noprint;
    select distinct quote(trim(party_number)) into: ubo_company_numbers
        separated by ',' from x_company0;
    create table PARTY_ASSOC_VIEW as select * from corevw.PARTY_ASSOC_VIEW where
        party_number in (&ubo_company_numbers);
quit;
%end;
%else %do;

proc sql noprint;
    create table PARTY_ASSOC_VIEW as select * from corevw.PARTY_ASSOC_VIEW;
quit;
%end;

proc sql noprint;
    create table companies_ubos as select companies.*
        /*,TRIM(replace(assoc.CNTR_TYPE,char(9),'')) as UBO_FULL_NAME*/ ,
        assoc.CNTR_TYPE as UBO_FULL_NAME , substr(UBO_FULL_NAME, 1,
        find(UBO_FULL_NAME, ' ')-1) as UBO_FIRST_NAME , substr(UBO_FULL_NAME,
        index(UBO_FULL_NAME, ' ') +1) as UBO_LAST_NAME ,
        assoc.RELATIONSHIP_TYPE_CODE , assoc.CHANGE_BEGIN_DATE ,
        assoc.CHANGE_END_DATE , assoc.CHANGE_CURRENT_IND , assoc.OWNER_PCT ,
        assoc.PARTY_NUMBER
        /*, case
	when assoc.RELATED_PARTY_NUMBER is null then '99999'
	else assoc.RELATED_PARTY_NUMBER
	end as RELATED_PARTY_NUMBER*/
        ,assoc.RELATED_PARTY_NUMBER /*,assoc.SOURCE_SYSTEM_NAME*/ ,
        assoc.relationship_type_code as ASSOCIATE_ROLE_ID ,
        assoc.relationship_type_code as ASSOCIATE_ROLE_key
        /*,coalesce(person_role.id,'-') as ASSOCIATE_ROLE_KEY*/ from x_company0
        as companies left join PARTY_ASSOC_VIEW assoc on
        companies.party_number=assoc.party_number AND
        PARTY_ASSOC_VIEW.CHANGE_CURRENT_IND='Y';

    /*	left join core.SAR_ENTITY_PERSON_ROLE_TYPE  person_role on assoc.ASSOCIATE_ROLE_ID like person_role.AML_VALUE;*/
    create table ubos_with_party_number as select trim(related_party_number) as
        num from companies_ubos where related_party_number is not null;
quit;
%lap(ubo links);

/* 3.C. GET PERSONS */
proc append base=c_party data=case_person force;
run;

proc append base=c_party data=ubos_with_party_number force;
run;

libname DUSER oracle PATH="&AML_PATH" SCHEMA="&DB_AML_SCHEMA" connection=global
    authdomain="&AUTHDOMAIN_CORE" DBMAX_TEXT=32767 PRESERVE_NAMES=YES;

proc sql;
    connect using DUSER as oracle;
    insert into DUSER.PARTY_NUMBERS select distinct(num) from c_party;
    create table x_person00 as select * from connection to oracle(SELECT
        FSC_PARTY_DIM.PARTY_KEY as party_key, FSC_PARTY_DIM.PARTY_NUMBER as
        party_number, case when FSC_PARTY_DIM.PARTY_TYPE_DESC='B' then
        'ORGANIZATION' when FSC_PARTY_DIM.PARTY_TYPE_DESC='C' then
        'ORGANIZATION' when FSC_PARTY_DIM.PARTY_TYPE_DESC='I' then 'INDIVIDUAL'
        else FSC_PARTY_DIM.PARTY_TYPE_DESC end as party_type_desc, 'True' as
        my_client, FSC_PARTY_DIM.PARTY_TAX_ID AS tax_number,
        /*FSC_PARTY_DIM.email_address_1 AS email_address_1,
		FSC_PARTY_DIM.email_address_2 AS email_address_2,
		FSC_PARTY_DIM.email_address_3 AS email_address_3,*/
        FSC_PARTY_DIM.email_address AS email,
        /*FSC_PARTY_DIM.full_name_frn as full_name_frn,*/
        FSC_PARTY_DIM.PARTY_NAME as full_name,
        coalesce(fsc_party_dim.party_first_name,
        substr(fsc_party_dim.party_name, 1, instr(fsc_party_dim.party_name, ' ')
        - 1)) AS first_name, coalesce(fsc_party_dim.party_last_name,
        substr(fsc_party_dim.party_name, instr(fsc_party_dim.party_name, ' ') +
        1)) AS last_name,
        trim(REGEXP_REPLACE(REGEXP_REPLACE(FSC_PARTY_DIM.PARTY_MIDDLE_NAME,
        '^[\s\r\nـ-]+|[\s\r\nـ-]+$', ''), 'ـ|-', '')) AS arabic_name,
        /*fsc_party_dim.PARTY_MIDDLE_NAME as middle_name,*/
        FSC_PARTY_DIM.PARTY_ALIAS as alias, /*FSC_PARTY_DIM.SSN as ssn,*/
        FSC_PARTY_DIM.PARTY_TAX_ID_TYPE_CODE as ssn, CASE WHEN
        FSC_PARTY_DIM.party_gender IN ('M', 'F') THEN FSC_PARTY_DIM.party_gender
        ELSE '-' END AS gender, fsc_party_dim.PARTY_DATE_OF_BIRTH as birthdate,
        FSC_PARTY_DIM.citizenship_country_code as nationality1,
        FSC_PARTY_DIM.citizenship_country_code_2 as nationality2,
        FSC_PARTY_DIM.citizenship_country_code_3 as nationality3,
        /*FSC_PARTY_DIM.residence_country_code as residence, */
        FSC_PARTY_DIM.residence_country_code as residence,
        /*FSC_PARTY_DIM.residence_since as residence_since,*/
        FSC_PARTY_DIM.occupation_desc AS occupation, CASE WHEN
        FSC_PARTY_DIM.politically_exposed_person_ind='Y' OR
        FSC_PARTY_DIM.politically_exposed_person_ind='N' THEN
        FSC_PARTY_DIM.politically_exposed_person_ind ELSE 'N' END as
        TAX_REG_NUMBER,
        trim(REGEXP_REPLACE(REGEXP_REPLACE(FSC_PARTY_DIM.employer_name,
        '^[\s\r\nـ-]+|[\s\r\nـ-]+$', ''), 'ـ|-', '')) AS EMPLOYER_NAME, CASE
        WHEN FSC_PARTY_DIM.party_deceased_ind IN ('1', '0', 'Y', 'N') THEN CASE
        WHEN FSC_PARTY_DIM.party_deceased_ind IN ('1', 'Y') THEN 'True' ELSE
        'False' END ELSE NULL END AS deceased, FSC_PARTY_DIM.party_deceased_date
        AS date_deceased, FSC_PARTY_DIM.party_place_of_birth AS birth_place,
        FSC_PARTY_DIM.PARTY_MOTHERS_NAME AS mothers_name,
        FSC_PARTY_DIM.party_prefix AS prefix, FSC_PARTY_DIM.party_title AS
        title2, FSC_PARTY_DIM.source_of_wealth AS source_of_wealth,
        /*CASE
		WHEN FSC_PARTY_DIM.is_protected = 'Y' THEN 'True'
		WHEN FSC_PARTY_DIM.is_protected = 'F'  THEN 'False'
		ELSE NULL
		END as is_protected,*/
        /*FSC_PARTY_DIM.ID_NUMBER as id_number,*/
        /*FSC_PARTY_DIM.PARTY_IDENTIFICATION_ID as id_number, CASE WHEN FSC_PARTY_DIM.COUNTRY_OF_BIRTH = '-1' THEN NULL else FSC_PARTY_DIM.COUNTRY_OF_BIRTH end as country_of_birth,*/
        /* Companies */ FSC_PARTY_DIM.party_name as name,
        FSC_PARTY_DIM.doing_business_as_name as commercial_name,
        FSC_PARTY_DIM.incorporation_legal_form_type as incorporation_legal_form,
        /* '' as incorporation_legal_form, */
        /*FSC_PARTY_DIM.party_identification_id AS incorporation_number,*/
        coinc.identification_number AS incorporation_number,
        FSC_PARTY_DIM.industry_desc AS business,
        /*FSC_PARTY_DIM.entity_status AS entity_status,
		FSC_PARTY_DIM.entity_status_date AS entity_status_date,*/
        /*FSC_PARTY_DIM.url_1 AS url_1,
		FSC_PARTY_DIM.url_2 AS url_2,
		FSC_PARTY_DIM.url_3 AS url_3,*/
        FSC_PARTY_DIM.url AS url, FSC_PARTY_DIM.org_state_of_business_name AS
        incorporation_state, coalesce
        (FSC_PARTY_DIM.org_country_of_business_code,
        FSC_PARTY_DIM.citizenship_country_code, null)
        incorporation_country_code,
        /*FSC_PARTY_DIM.org_country_of_business_code as incorporation_country_code,*/
        FSC_PARTY_DIM.PARTY_DATE_OF_BIRTH as incorporation_date, CASE WHEN
        FSC_PARTY_DIM.business_closed=1 THEN 'True' WHEN
        FSC_PARTY_DIM.business_closed=0 THEN 'False' ELSE NULL END AS
        business_closed, FSC_PARTY_DIM.business_closed_date AS
        date_business_closed, FSC_PARTY_DIM.CHANGE_BEGIN_DATE as
        change_begin_date, FSC_PARTY_DIM.CHANGE_END_DATE as change_end_date,
        FSC_PARTY_DIM.CHANGE_CURRENT_IND as change_current_ind,
        passport.identification_number as PASSPORT_NUMBER,
        passport.issue_country as PASSPORT_COUNTRY, eid.identification_number as
        id_number from "CORE"."PARTY_NUMBERS" party_numbers left join
        core.fsc_party_dim fsc_party_dim on
        party_numbers.num=fsc_party_dim.party_number AND
        fsc_party_dim.CHANGE_CURRENT_IND='Y' left join ( select
        PRIMARY_ENTITY_NUMBER as party_number, IDENTIFICATION_NUMBER AS
        identification_number, issue_country , ROW_NUMBER() over (partition by
        PRIMARY_ENTITY_NUMBER order by issue_date desc ) as ran from
        core.fsc_party_ident_dim where identification_type in ('PASSP') and
        PRIMARY_ENTITY_NUMBER in (select num from "CORE"."PARTY_NUMBERS") )
        passport on passport.party_number=FSC_PARTY_DIM.party_number and
        passport.ran=1 left join ( select PRIMARY_ENTITY_NUMBER as party_number,
        IDENTIFICATION_NUMBER AS identification_number, ROW_NUMBER() over
        (partition by PRIMARY_ENTITY_NUMBER order by issue_date desc ) as rand
        from core.fsc_party_ident_dim where identification_type in ('EID') and
        PRIMARY_ENTITY_NUMBER in (select num from "CORE"."PARTY_NUMBERS") ) eid
        on eid.party_number=FSC_PARTY_DIM.party_number and eid.rand=1
        /* Incorporation number, latest COINC record per party */
        left join ( select PRIMARY_ENTITY_NUMBER as party_number,
        IDENTIFICATION_NUMBER AS identification_number, ROW_NUMBER() over
        (partition by PRIMARY_ENTITY_NUMBER order by issue_date desc nulls last)
        as rn from core.fsc_party_ident_dim where identification_type in
        ('COINC') and PRIMARY_ENTITY_NUMBER in (select num from
        "CORE"."PARTY_NUMBERS") ) coinc on
        coinc.party_number=FSC_PARTY_DIM.party_number and coinc.rn=1 );
    disconnect from oracle;
quit;
%lap(persons query);

libname duser clear;

/* MAPPING */
proc sql;
    create table x_person0 as select item.tax_number as tax_number,
        item.tax_number as ssn, item.TAX_REG_NUMBER as tax_reg_number, case when
        item2.UBO_FULL_NAME='' then item.NAME else item2.UBO_FULL_NAME end as
        ubo_name, item.name as name, item.name as party_name, item.birthdate as
        birthdate, item.NATIONALITY1 as nationality1, item.NATIONALITY2 as
        nationality2, item.NATIONALITY3 as nationality3, item.RESIDENCE as
        residence, item.PASSPORT_COUNTRY as passport_country,
        item.PASSPORT_NUMBER as passport_number, item.PARTY_NUMBER as
        party_number, item.ID_NUMBER as id_number, item.PARTY_NUMBER as cif,
        item.first_name as first_name, /*item.middle_name as middle_name,*/
        item.last_name as last_name, item.GENDER as gender, item.EMAIL as email,
        item.OCCUPATION as occupation,
        /*item.EMPLOYER_COUNTRY_CODE_ID as employer_country_code,*/
        item.EMPLOYER_NAME as employer_name,
        /*item.EMPLOYER_PHONE_NUMBER as employer_phone_number,
		item.EMPLOYER_ADDRESS as employer_address,
		item.EMPLOYER_CITY as employer_city,*/
        item.DATE_DECEASED as deceased_date, item.DECEASED as deceased,
        item.BIRTH_PLACE as birth_place, item.MOTHERS_NAME as mothers_name,
        item.PREFIX as prefix, case when item.TITLE2 ne "" then
        propcase(item.TITLE2) else '-' end as title2, item.SOURCE_OF_WEALTH as
        source_of_wealth, item.PARTY_KEY as party_key , '' as reason , '' as
        significance , 'True' as myclient length=5 , uuidgen() as
        relationship_id , uuidgen() as sar_person_id , 1 as version ,
        "&report_id" as rr_report_id from x_person00 item left join
        companies_ubos item2 on item2.RELATED_PARTY_NUMBER=item.party_number;
quit;

/***/
/* proc sql; */
/* 	create table x_person_ubo0 as */
/* 	select */
/* 	B.* */
/* 	'' as tax_number, '' as ssn, '' as tax_reg_number, item.UBO_FULL_NAME as */
/* 	ubo_name, item.UBO_FULL_NAME as name, item.UBO_FULL_NAME as party_name, '' as */
/* 	birthdate, '' as nationality1, '' as nationality2, '' as nationality3, '' as */
/* 	residence, '' as passport_country, '' as passport_number,  */
/* 		item.RELATED_PARTY_NUMBER as party_number, '' as cif, item.UBO_FIRST_NAME as */
/* 		first_name, '' as PARTY_MIDDLE_NAME as middle_name, item.UBO_LAST_NAME as */
/* 		last_name, '' as gender, '' as email, '' as occupation, '' as */
/* 		identification_type, '' as employer_country_code, '' as employer_name, '' as */
/* 		employer_phone_number, '' as employer_address, '' as employer_city, '' as */
/* 		deceased_date, '' as deceased, '' as birth_place, '' as mothers_name, '' as */
/* 		prefix, '' as title2, '' as source_of_wealth, '' as party_key */
/* 		, '' as reason */
/* 		, '' as significance */
/* 		, 'False' as myclient length=5 */
/* 		, uuidgen() as relationship_id */
/* 		, uuidgen() as sar_person_id */
/* 		, 1 as version */
/* 		, "&report_id" as rr_report_id */
/* 		from companies_ubos as item ; */
/* quit; */
/*  */
/* data x_person_ubo0; */
/* 	set x_person_ubo0(keep=first_name last_name gender birthdate cif nationality1 */
/* 	deceased */
/* 	email occupation residence tax_number tax_reg_number */
/* 	passport_number passport_country reason */
/* 	employer_name */
/* 	employer_phone_number employer_address employer_city employer_country_code */
/* 	deceased_date birth_place mothers_name prefix title2 source_of_wealth */
/* 	middle_name */
/* 	nationality2 nationality3 ssn name significance relationship_id myclient */
/* 	party_number ubo_name rr_report_id version sar_person_id); */

/* run; */
data x_person;
    set x_person0(keep=first_name last_name gender birthdate cif nationality1
        deceased email occupation residence tax_number tax_reg_number
        passport_number passport_country id_number reason
        employer_name/* employer_phone_number employer_address employer_city employer_country_code*/
        deceased_date birth_place mothers_name prefix title2 source_of_wealth
        /*middle_name*/ nationality2 nationality3 ssn name significance
        relationship_id myclient party_number ubo_name rr_report_id version
        sar_person_id);
    created_at_dttm=&starttime;
    last_updated_at_dttm=&starttime;
run;

PROC SORT DATA=x_person NODUPKEY;
    BY cif;
RUN;

/*proc append base=x_person data=x_person_ubo0 force;*/
/* 3.P.8 Add Phone Numbers and Addresses */
/* to-do ----> Check Phone Numbers, addresses, person identification */
%if %sysfunc(exist(x_person0)) %then %do;
    %create_sar_person_added_data;

proc append base=x_phone_number data=x_phone_number_p force;

proc append base=x_address data=x_address_p force;
    %end;
run;
%lap(person mapping and added data);

/******************************************************************************************/
/* 3.EX External Parties */
/*************************/

/* 3.EX.1 Get External Numbers from Bridge */
proc sql;
    create table ext_numbers as select ext_party_account_comp_key as num from
        pgsql.tm_case_x_ext where cases_id="&cases_id";
quit;

proc append base=ext_numbers data=c_x_party force;
run;

libname DUSER oracle PATH="&AML_PATH" SCHEMA="&DB_AML_SCHEMA" connection=global
    authdomain="&AUTHDOMAIN_CORE" DBMAX_TEXT=32767 PRESERVE_NAMES=YES;

proc sql;
    connect using DUSER as oracle;
    insert into DUSER.EXT_PARTY_NUMBERS select num from ext_numbers;
    create table all_external as select * from connection to oracle( SELECT
        a.EXT_PARTY_ACCOUNT_KEY, a.EXTERNAL_PARTY_NUMBER, a.EXT_PARTY_TYPE_DESC,
        a.FULL_NAME, CASE WHEN INSTR(a.full_name, ' ') > 0 THEN
        SUBSTR(a.full_name, 1, INSTR(a.full_name, ' ') - 1) ELSE a.full_name END
        AS first_name, CASE WHEN INSTR(a.full_name, ' ') > 0 THEN
        SUBSTR(a.full_name, INSTR(a.full_name, ' ') + 1) ELSE NULL END AS
        last_name, a.IDENTIFICATION_ID, a.BIRTH_DATE, a.ACCOUNT_NUMBER,
        b.bank_swift_number as swift, b.bank_name as institution_name,
        a.BRANCH_NAME AS BRANCH, a.EXT_PARTY_ACCOUNT_COMP_KEY,
        a.CHANGE_CURRENT_IND, a.FULL_NAME as BENEFICIARY from
        "CORE"."EXT_PARTY_NUMBERS" ext_party_numbers join
        core.fsc_ext_party_account_dim a on
        ext_party_numbers.num=a.EXTERNAL_PARTY_NUMBER AND
        a.CHANGE_CURRENT_IND='Y' left join core.fsc_bank_dim b on a.bank_number=
        b.bank_number
        /* 			left join CORE.fsc_bank_dim fsc_bank_dim on FSC_EXT_PARTY_ACCOUNT_DIM.bank_number = fsc_bank_dim.bank_number */
        );
    disconnect from oracle;
quit;

%lap(external query);

/* 3.EX.3 External Account Mapping */

/***********************************/
proc sql noprint;
    create table x_external_account0 as select '' as branch_name , '' as
        branch_address , '' as branch_city , '' as branch_state , a.branch ,
        a.EXT_PARTY_TYPE_DESC , a.EXTERNAL_PARTY_NUMBER as account
        /*   ,a.EXTERNAL_PARTY_NUMBER_1 as account*/
        /*   ,a.EXTERNAL_PARTY_NUMBER_1 as person1_number
	,a.EXTERNAL_PARTY_NUMBER_1 as party_number*/
        , a.EXT_PARTY_ACCOUNT_KEY as person1_key , a.EXT_PARTY_ACCOUNT_KEY as
        account_key , '' as personal_account_type /*,a.change_begin_date*/ , ''
        as currency_code /*	,a.account_name*/ /*,a.account_name as beneficiary*/
        , . as opened , . as closed , '' as non_bank_institution /*	,a.iban*/ ,
        '' as client_number , '' as status_code , 0 as balance , '' as
        danish_bank ,a.institution_name /*,a.institution_code*/ , a.swift
        ,a.beneficiary , 'EXT' as account_level_code , 'PAH' as role_id ,
        'False' as myclient length=5 , uuidgen() as relationship_id , uuidgen()
        as sar_account_id , 1 as version , "&report_id" as rr_report_id from
        all_external a
        /* where upcase(a.ext_party_type_desc) <> 'INDIVIDUAL' and
	upcase(a.ext_party_type_desc) <> 'ORGANIZATION' */
        ;
quit;

data x_external_account;
    set x_external_account0(keep=/*institution_name institution_code*/
        institution_name swift branch account personal_account_type
        currency_code /*account_name*/ opened closed non_bank_institution
        beneficiary /*iban*/ status_code client_number balance
        /*person1_number*/ myclient relationship_id branch_name branch_address
        branch_city branch_state sar_account_id rr_report_id version);
run;

proc sort data=x_external_account out=x_external_account nodupkey;
    by account;
run;

proc append base=x_account2 data=x_external_account force;
run;

/* 3.EX.4 External Persons Mapping */
/***********************************/
%global existing_ext_persons;
%let existing_ext_persons=AND compress(a.EXTERNAL_PARTY_NUMBER) not in (select
    compress(cif) from tmp.sar_person_fv);

proc sql;
    create table x_external_persons0 as select a.EXT_PARTY_ACCOUNT_KEY as
        party_key , a.EXT_PARTY_TYPE_DESC , substr(a.full_name, 1,
        find(a.full_name, ' ')-1) as first_name , substr(a.full_name,
        index(a.full_name, ' ') +1) as last_name , '' as ubo_name , a.full_name
        as name , '' as gender , a.birth_date , a.EXTERNAL_PARTY_NUMBER as cif ,
        a.EXTERNAL_PARTY_NUMBER as party_number , '' as nationality1 , '' as
        nationality2 , '' as nationality3 , '' as phone1_tph_communication_type
        , '' as phone1_tph_contact_type_id /*,a.phone1_tph_number*/ , '' as
        phone1_tph_country_prefix length=4 , '' as phone1_tph_ext , '' as
        phone2_tph_communication_type , '' as phone2_tph_contact_type_id
        /*,a.phone2_tph_number*/ , '' as phone2_tph_country_prefix length=4 , ''
        as phone2_tph_ext , '' as phone3_tph_communication_type , '' as
        phone3_tph_contact_type_id , '' as phone3_tph_number , '' as
        phone3_tph_country_prefix length=4 , '' as phone3_tph_ext , '-' as
        address_type length=50 /*	,a.address
	,a.city
	,a.zip
	,a.state*/ , '' as town
        , '' as country_code_id , '' as address_type2 length=50 , '' as address2
        , '' as city2 , '' as zip2 , '' as state2 , '' as town2 , '' as
        country_code_id2 , '' as email , '' as occupation , '' as
        passport_number , '' as residence /*,a.party_tax_id as tax_number*/ , ''
        as tax_registeration_number , '' as passport_country , '' as id_number ,
        '' as employer_name , '' as employer_phone_number , '' as
        employer_address , '' as employer_city , '' as employer_country_code_id
        as employer_country_code , 'False' as deceased , . as deceased_date , ''
        as birth_place , '' as mothers_name , '' as prefix , '' as title2 , ''
        as source_of_wealth , '' as middle_name /*,a.party_tax_id as ssn*/ ,
        a.IDENTIFICATION_ID /* remove non printable values. */ , '' as
        identification_type , '' as issuing_country , . as
        identification_expiry_date , . as identification_issue_date , '' as
        identification_issued_by , 'False' as myclient length=5 , uuidgen() as
        relationship_id , uuidgen() as sar_person_id , 1 as version ,
        "&report_id" as rr_report_id
        /* from all_external a where upcase(a.ext_party_type_desc)='INDIVIDUAL'; */
        from all_external a where
        upcase(a.ext_party_type_desc)='123456789ebbbbbb';
quit;

/* External Companies Mapping */
%global existing_ext_company;
%let existing_ext_company=AND compress(a.EXTERNAL_PARTY_NUMBER) not in (select
    compress(cif) from tmp.sar_company_fv);

proc sql;
    create table x_external_companies0 as select a.EXT_PARTY_ACCOUNT_KEY ,
        a.full_name as name , a.full_name as commercial_name ,
        a.EXT_PARTY_TYPE_DESC , a.EXTERNAL_PARTY_NUMBER as cif
        /*  ,a.change_begin_date*/ , '' as org_country_of_business_code , '' as
        business , '' as address_type length=50
        /*   ,a.address
	,a.city
	,a.zip
	,a.state */ , '' as town , '' as
        country_code_id , '' as phone1_tph_communication_type , '' as
        phone1_tph_contact_type_id /*	,a.phone1_tph_number*/ , '' as
        phone1_tph_country_prefix length=4 , '' as phone1_tph_ext , '' as
        phone2_tph_communication_type , '' as phone2_tph_contact_type_id
        /*		,a.phone2_tph_number*/ , '' as phone2_tph_country_prefix length=4 , ''
        as phone2_tph_ext , '' as phone3_tph_communication_type , '' as
        phone3_tph_contact_type_id , '' as phone3_tph_number , '' as
        phone3_tph_country_prefix length=4 , '' as phone3_tph_ext
        /*	,a.PARTY_TAX_ID as tax_number*/ , '' as tax_reg_number , a.birth_date
        as incorporation_date , '' as email , 'False' as business_closed , . as
        business_closed_date , '' as url , '' as incorporation_legal_form ,
        a.EXT_PARTY_ACCOUNT_KEY as party_key , a.EXTERNAL_PARTY_NUMBER as
        party_number , a.IDENTIFICATION_ID as incorporation_number , 'False' as
        myclient length=5 , '' as incorporation_state , '' as
        incorporation_country_code , uuidgen() as relationship_id , uuidgen() as
        sar_company_id , 1 as version , "&report_id" as rr_report_id
        /* from all_external a where upcase(a.ext_party_type_desc)='ORGANIZATION' */
        from all_external a where
        upcase(a.ext_party_type_desc)='123456789ebbbbbb' order by
        a.EXTERNAL_PARTY_NUMBER/*,a.change_begin_date*/ descending;
quit;

%if %sysfunc(exist(x_external_persons0)) %then %do;

data x_external_persons;
    set x_external_persons0(keep=first_name last_name gender birth_date cif
        nationality1 email occupation residence /*tax_number */ passport_number
        passport_country id_number employer_name employer_phone_number
        employer_address employer_city employer_country_code deceased_date
        birth_place mothers_name prefix title2 source_of_wealth middle_name
        nationality2 nationality3 /*ssn */name myclient relationship_id
        party_number ubo_name sar_person_id rr_report_id version);
run;

proc append base=x_person data=x_external_persons force;
run;

%end;

%if %sysfunc(exist(x_external_companies0)) %then %do;

data x_external_companies;
    set x_external_companies0(keep=name cif incorporation_country_code business
        /*tax_number*/ tax_reg_number incorporation_date email business_closed
        business_closed_date url incorporation_legal_form commercial_name
        incorporation_number incorporation_state myclient relationship_id
        rr_report_id version sar_company_id);
run;

proc append base=x_company data=x_external_companies force;
run;

%end;

/*end the external part*/
/**********************************************************************************/
/* Dealing with related fields */

/* e.g. t_conductor, to_account, from_account, to_acc_per_comp, from_acc_per_com */
data final_accounts;
    set x_account2 (keep=relationship_id account myclient);
run;

proc sort data=x_person out=x_person;
    by party_number;
run;

/*proc sort data=x_person out=x_person nodupkey;
by ubo_name;
run; */
data final_persons;
    set x_person (keep=relationship_id cif party_number ubo_name myclient);
run;

data final_companies;
    set x_company (keep=relationship_id cif myclient);
run;

/* Add t_entity (company_id) */
proc sql noprint;
    create table x_account2 as select acc.* , case when acc.owner_type eq 'C'
        then comp.relationship_id else '' end as company_id from x_account2 acc
        left join final_companies comp on acc.person1_number=comp.cif;
quit;

data x_account;
    set x_account2 (keep=company_id institution_name institution_code swift
        branch account personal_account_type reason currency_code account_name
        opened closed non_bank_institution beneficiary iban status_code
        client_number /*balance*/ significance relationship_id myclient
        /*date_balance*/ sar_account_id rr_report_id version);
    created_at_dttm=&starttime;
    last_updated_at_dttm=&starttime;
run;

/* UBO Mapping */
proc sort data=final_persons out=final_persons;
    by descending cif;
run;

proc sql;
    create table x_ubo as select bridge.ASSOCIATE_ROLE_KEY as role_id ,
        comp.relationship_id as company_relationship_id , fp.relationship_id as
        person_relationship_id , uuidgen() as sar_ubo_id , 1 as version ,
        "&report_id" as rr_report_id from companies_ubos bridge join
        final_persons fp on fp.party_number=bridge.related_party_number
        /*fp.ubo_name=bridge.UBO_FULL_NAME*/ join final_companies comp on
        bridge.party_number=comp.cif order by fp.cif desc, fp.ubo_name desc;
quit;

/*get one UBO from company*/

/* to-do ---> check who is the ubo (conductor), which UBO is the conductor?*/
data x_ubo_oneATRN;
    set x_ubo;
    retain n;

    if first.company_relationship_id then do;
        n=1;
        output;
    end;
run;

/*set the final UBOs*/
data final_ubo;
    set x_ubo;
run;

proc sort data=x_ubo NODUPKEY;
    by _ALL_;
run;

/*  */
data x_person;
    set x_person (drop=party_number ubo_name);
run;

proc sort data=final_ubo;
    by company_relationship_id;
run;

/*get one UBO from final_ubo*/
data final_ubo_one;
    set final_ubo;
    by company_relationship_id;
    retain n;

    if first.company_relationship_id then do;

        if role_id="ATR" then do;
            n=1;
            output;
        end;
    end;
run;

/* Signatories */

/* proc sql;
create table x_signatory as
select acc.relationship_id as account_relationship_id, p.relationship_id as
person_relationship_id
, '' as signatory_person_name
, 'PAH' as role_id length=8
, uuidgen() as sar_signatory_id
, 1 as version
, "&report_id" as rr_report_id
from x_account2 acc join final_persons p on acc.person1_number=p.cif;
run; */
proc sql;
    create table x_signatory_ssign as select sig.account_relationship_id as
        account_relationship_id, p.relationship_id as person_relationship_id ,
        '' as signatory_person_name /* ,'SSIGN' as role_id length=8 */
        ,sig.role_id as role_id length=8 , uuidgen() as sar_signatory_id , 1 as
        version , "&report_id" as rr_report_id from allSigOwner sig join
        final_persons p on sig.party_number=p.cif;
run;

/* proc append base=x_signatory data=x_signatory_ssign force;
run; */
Data x_signatory;
    set x_signatory_ssign;
run;

/*proc append base=sig_ALL data=x_signatory force;*/

/*proc append base=final_accountsALL data=x_account2 force; */
Data sig_ALL;
    set x_signatory;
run;

Data final_accountsALL;
    set x_account2;
run;

/* Transactions:  update relationship for from and to*/
proc sql noprint;
    create table x_transaction as select trn.* , to_acc.relationship_id as
        to_account , from_acc.relationship_id as from_account ,
        to_person.relationship_id as to_person , from_person.relationship_id as
        from_person , to_company.relationship_id as to_company ,
        from_company.relationship_id as from_company , case when
        trn.to_account_person_type='P' then to_person.relationship_id when
        trn.to_account_person_type='C' then to_company.relationship_id else
        to_acc.relationship_id end as to_acc_per_comp , case when
        trn.from_account_person_type='P' then from_person.relationship_id when
        trn.from_account_person_type='C' then from_company.relationship_id else
        from_acc.relationship_id end as from_acc_per_comp, case when
        trn.to_account_person_type='P' and to_person.myclient='True' then
        "My Client - Person" when trn.to_account_person_type='P' and
        to_person.myclient='False' then "Other - Person" when
        trn.to_account_person_type='C' and to_company.myclient='True' then
        "My Client - Entity" when trn.to_account_person_type='C' and
        to_company.myclient='False' then "Other - Entity" when
        trn.to_account_person_type='A' and to_acc.myclient='True' then
        "My Client - Account" when trn.to_account_person_type='A' and
        to_acc.myclient='False' then "Other - Account" else "" end as
        to_node_type ,case when trn.from_account_person_type='P' and
        from_person.myclient='True' then "My Client - Person" when
        trn.from_account_person_type='P' and from_person.myclient='False' then
        "Other - Person" when trn.from_account_person_type='C' and
        from_company.myclient='True' then "My Client - Entity" when
        trn.from_account_person_type='C' and from_company.myclient='False' then
        "Other - Entity" when trn.from_account_person_type='A' and
        from_acc.myclient='True' then "My Client - Account" when
        trn.from_account_person_type='A' and from_acc.myclient='False' then
        "Other - Account" else "" end as from_node_type , case when
        from_acc.myclient ne "True" and sig.person_relationship_id is not null
        then sig.person_relationship_id else case when conductor.relationship_id
        is not null then conductor.relationship_id else case when
        ubo_comp_conductor.person_relationship_id is not null then
        ubo_comp_conductor.person_relationship_id else case when
        sig.person_relationship_id is not null then sig.person_relationship_id
        else case when ubo.person_relationship_id is not null then
        ubo.person_relationship_id else "" end end end end end as t_conductor
        from x_transaction0 trn left join final_accountsALL to_acc on
        to_acc.account=trn.to_account_number left join final_accountsALL
        from_acc on from_acc.account=trn.from_account_number left join
        final_persons to_person on to_person.cif=trn.to_person_number and
        to_person_number is not null left join final_persons from_person on
        from_person.cif=trn.from_person_number and from_person_number is not
        null left join final_companies to_company on
        to_company.cif=trn.to_company_number left join final_companies
        from_company on from_company.cif=trn.from_company_number left join
        final_persons conductor on conductor.cif=trn.executing_party_number and
        executing_party_number is not null left join final_companies
        comp_conductor on comp_conductor.cif=trn.executing_party_number left
        join final_ubo_one ubo_comp_conductor on
        ubo_comp_conductor.company_relationship_id=comp_conductor.relationship_id
        and ubo_comp_conductor.role_id="ATR" left join sig_ALL sig on
        sig.account_relationship_id=from_acc.relationship_id and
        sig.role_id="PAH" left join final_ubo_one ubo on
        ubo.company_relationship_id=from_acc.company_id and ubo.role_id="ATR";
quit;
%lap(mapping and transaction links);

/* Transaction */
data x_transaction;
    set x_transaction(keep=date_transaction amount_local to_foreign_amount
        from_foreign_amount from_foreign_currency_code transaction_type
        transaction_currency to_foreign_currency_code to_foreign_exchange_rate
        from_foreign_exchange_rate teller authorized transactionnumber
        internal_ref_number transaction_location transaction_description
        transmode_code to_account_person_type from_funds_code to_country
        to_node_type from_node_type from_account_person_type to_funds_code
        from_country transaction_direction late_deposit to_account from_account from_balance_amount to_balance_amount
        to_person from_person to_company from_company from_acc_per_comp
        to_acc_per_comp value_date date_posting t_conductor relationship_id
        rr_report_id version sar_transaction_id);
    created_at_dttm=&starttime;
    last_updated_at_dttm=&starttime;
run;

PROC SORT DATA=x_transaction NODUPKEY;
    BY transactionnumber;
RUN;

/*  */
/* proc sql outobs=1; */
/* 	create table branch_info as select  branch_name/*,branch_address,branch_city,branch_state */
/* 	from x_account2 where client_number =  "&primary_cif."  and branch_name is not null; */
/* 	run; */
/* quit; */
/*  */
/*  */
/*  */
/* %let dsid=%sysfunc(open(branch_info)); */
/* %let nobs=%sysfunc(attrn(&dsid,nlobs)); */
/* %let dsid=%sysfunc(close(&dsid)); */
/*  */
/* %global branch_name /*branch_address branch_city branch_state*/
;
*/
/* MAPPING */
/* %if &nobs>0 %then %do;
*/
/* proc sql ;
*/
/* 	select  branch_name/*,branch_address,branch_city,branch_state */ into :branch_name/*,:branch_address,:branch_city,:branch_state */
/* 	from branch_info;
*/
/* 	run;
*/
/* quit;
*/
/* %end;
*/
/* %else %do;
*/
/* 	%let branch_name=;
*/
/* 	%let branch_address=;
*/
/* 	%let branch_city=;
*/
/* 	%let branch_state=;
*/
/* %end;
*/
/* data fieldValues;
*/
/* 	set tmp.fieldValues;
*/
/* 	rentity_branch="&branch_name.";
*/
/* 	bank_address="&branch_address.";
*/
/* 	bank_city="&branch_city.";
*/
/* 	bank_state="&branch_state.";
*/
/* run;
*/
/*  */
/* proc sql;
*/
/* update pgsql.rr_report */
/* set rentity_branch="&branch_name.", */
/* 	bank_address="&branch_address.", */
/* 	bank_city="&branch_city.", */
/* 	bank_state="&branch_state." */
/* where rr_report_id = "&report_id";
*/
/* quit;
*/
	
/* 4. Write Data into postgres */

%let unlockUrl=&serverNm/svi-datahub/locks/documents?type=rr_report%nrstr(&id)=&report_id;
/* LOCK DOCUMENT */
%let
    unlockUrl=&serverNm/svi-datahub/locks/documents?type=rr_report%nrstr(&id)=&report_id;
filename resp5a temp;
filename resp5c temp;

proc http url="&unlockUrl" proxyhost="" out=resp5a method="post"
    ct="application/json; text/plain" oauth_bearer=sas_services;
    debug level=2;
quit;

%lap(lock document);

/* Report Data Here */

/* Child Entities Data */
%macro sar;
    proc sql;
        create table reference_list as select lists.list_id, lists.list_nm,
            items.code from pgsqlm.dh_reference_table lists inner join
            pgsqlm.dh_reference_table_item items on lists.list_id=items.list_id
            /* where upper(lists.list_nm) like 'GOAML%' */ order by
            lists.list_nm asc ;
    quit;
    %lap(reference lists);

    /*** */
    proc sql;
        create table x_account_last as select account.* ,list_currency.code as
            currency_code_ref ,list_non_bank.code as non_bank_institution_ref
            ,list_account_type.code as personal_account_type_ref
            ,list_status.code as status_code_ref from x_account account
            /* Currency */ left join reference_list list_currency on
            account.currency_code=list_currency.code and list_currency.list_nm=
            "currency" /* Non Bank Institution */ left join reference_list
            list_non_bank on account.non_bank_institution=list_non_bank.code and
            list_non_bank.list_nm="boolean" /*Personal Account Type */ left join
            reference_list list_account_type on account.personal_account_type=
            list_account_type.code and list_account_type.list_nm=
            "rr_account_type" /* Status Code */ left join reference_list
            list_status on account.status_code=list_status.code and
            list_status.list_nm="account_status_type" ;
    quit;

    /* 3. Rebuild X_ACCOUNT */
    data x_account (keep=_all_);
        set x_account_last( drop=currency_code non_bank_institution
            personal_account_type status_code rename=( currency_code_ref=
            currency_code non_bank_institution_ref=non_bank_institution
            personal_account_type_ref=personal_account_type status_code_ref=
            status_code ));
        /* sar_account_id = put(uuidgen(), $uuid.); */
        /*         created_at_dttm = &starttime; */
        /*         last_updated_at_dttm = &starttime; */
    run;

    data x_signatory (keep=_all_);
        set x_signatory;
        created_at_dttm=&starttime;
        last_updated_at_dttm=&starttime;
    run;

    proc sql;
        create table x_address_last as select address.* ,list_con.code as
            contact_code ,country_code_id.code as country_code from x_address
            address left join reference_list list_con on address.address_type=
            list_con.code and list_con.list_nm="sar_contact_type" left join
            reference_list country_code_id on address.country_code_id=
            country_code_id.code and country_code_id.list_nm="country";

    quit;

    data x_address (keep=_all_);
        set x_address_last(drop=address_type country_code_id
            rename=(contact_code=address_type country_code=country_code_id ) );

        length sar_address_id $32;
        sar_address_id=put(uuidgen(), $uuid.);
        created_at_dttm=&starttime;
        last_updated_at_dttm=&starttime;
    run;
    %split_phones(intable=x_phone_number,outtable=x_phone_number);

    proc sql;
        create table x_phone_number_last as select phones.* ,list_comm.code as
            communication_code ,list_con.code as contact_code from
            x_phone_number phones left join reference_list list_comm on
            phones.tph_communication_type=list_comm.code and list_comm.list_nm=
            "sar_communication_Type" left join reference_list list_con on
            phones.tph_contact_type_id=list_con.code and list_con.list_nm=
            "sar_contact_type";
    quit;

    data x_phone_number (keep=_all_);
        set x_phone_number_last(drop=tph_communication_type tph_contact_type_id
            rename=( communication_code=tph_communication_type contact_code
            =tph_contact_type_id) );

        /*length sar_phone_number_id  $32;*/
        sar_phone_number_id=put(uuidgen(), $uuid.);
        created_at_dttm=&starttime;
        last_updated_at_dttm=&starttime;
    run;

    proc sql;
        create table x_person_last as select persons.* ,nationality1.code as
            ntl_1_code ,nationality2.code as ntl_2_code ,nationality3.code as
            ntl_3_code ,passport_country.code as pst_cou_code ,residence.code as
            res_code ,gender.code as gen_code from x_person persons left join
            reference_list nationality1 on persons.nationality1=
            nationality1.code and nationality1.list_nm="country" left join
            reference_list nationality2 on persons.nationality2=
            nationality2.code and nationality2.list_nm="country" left join
            reference_list nationality3 on persons.nationality3=
            nationality3.code and nationality3.list_nm="country" left join
            reference_list residence on persons.residence=residence.code and
            residence.list_nm="country" left join reference_list gender on
            persons.gender=gender.code and gender.list_nm="gender_type" left join
            reference_list passport_country on persons.passport_country=passport_country.code and
            passport_country.list_nm="country";
    quit;

    data x_person (keep=_all_);
        set x_person_last(drop=nationality1 nationality2 nationality3 residence
            passport_country gender rename=( pst_cou_code=passport_country
            ntl_1_code=nationality1 ntl_2_code=nationality2 ntl_3_code=
            nationality3 res_code=residence gen_code=gender) );

        /*length sar_phone_number_id  $32;*/
        sar_person_id=put(uuidgen(), $uuid.);
        created_at_dttm=&starttime;
        last_updated_at_dttm=&starttime;
    run;

    proc sql;
        create table x_company_last as select company.*, business_closed.code as
            bc, incorporation_country_code.code as icc,
            incorporation_legal_form.code as ilf from x_company company
            /* business_closed
       Reference List: boolean */ left join
            reference_list business_closed on company.business_closed=
            business_closed.code and business_closed.list_nm="boolean"
            /* incorporation_country_code
       Reference List: country */ left
            join reference_list incorporation_country_code on
            company.incorporation_country_code=incorporation_country_code.code
            and incorporation_country_code.list_nm="country"
            /* incorporation_legal_form
       Reference List: legal_form_type */
            left join reference_list incorporation_legal_form on
            company.incorporation_legal_form=incorporation_legal_form.code and
            incorporation_legal_form.list_nm="legal_form_type" ;
    quit;

    /* ============================================================
    FINAL COMPANY PREPARATION
    ============================================================ */
    data x_company (keep=_all_);
        set x_company_last( drop=business_closed incorporation_country_code
            incorporation_legal_form rename=( bc=business_closed icc=
            incorporation_country_code ilf=incorporation_legal_form ) );

        /*length sar_phone_number_id  $32;*/
        sar_person_id=put(uuidgen(), $uuid.);
        created_at_dttm=&starttime;
        last_updated_at_dttm=&starttime;
    run;

proc sql;

create table x_transaction_last as

select x_transaction.*

      ,from_country.code                 as from_count

      ,from_foreign_currency_code.code   as from_fore_curr_code

      ,from_funds_code.code              as from_fun_code

      ,to_account_person_type.code       as to_accou_per_type

      ,to_country.code                   as to_count

      ,to_foreign_currency_code.code     as to_fore_curr_code

      ,to_funds_code.code                as to_fun_code

      ,transmode_code.code               as trans_code

from x_transaction

left join reference_list from_country

       on x_transaction.from_country = from_country.code

      and from_country.list_nm = "country"

left join reference_list from_foreign_currency_code

       on x_transaction.from_foreign_currency_code = from_foreign_currency_code.code

      and from_foreign_currency_code.list_nm = "currency"

left join reference_list from_funds_code

       on x_transaction.from_funds_code = from_funds_code.code

      and from_funds_code.list_nm = "funds_type"

left join reference_list to_account_person_type

       on x_transaction.to_account_person_type = to_account_person_type.code

      and to_account_person_type.list_nm = "transaction_account_type"

left join reference_list to_country

       on x_transaction.to_country = to_country.code

      and to_country.list_nm = "country"

left join reference_list to_foreign_currency_code

       on x_transaction.to_foreign_currency_code = to_foreign_currency_code.code

      and to_foreign_currency_code.list_nm = "currency"

left join reference_list to_funds_code

       on x_transaction.to_funds_code = to_funds_code.code

      and to_funds_code.list_nm = "funds_type"

left join reference_list transmode_code

       on x_transaction.transmode_code = transmode_code.code

      and transmode_code.list_nm = "conduction_type"

;

quit;
 
	data x_transaction (keep=_all_);

		set x_transaction_last(drop=/*bank_country_code currency_code*/ from_country from_foreign_currency_code from_funds_code /*from_node_type */to_account_person_type to_country to_foreign_currency_code to_funds_code transmode_code 

		                       rename=( /* bank_count_code  = bank_country_code

	                                    curr_code           = currency_code */

	                                    from_count          = from_country 

	                                    from_fore_curr_code = from_foreign_currency_code

	                                    from_fun_code       = from_funds_code 

	                                    /* from_node_type   = from_node_type  */

	                                    to_accou_per_type   = to_account_person_type 

	                                    to_count            = to_country 

	                                    to_fore_curr_code   = to_foreign_currency_code

                                      	to_fun_code         = to_funds_code 

                                     	trans_code          = transmode_code ));
 
        /*length sar_phone_number_id  $32;*/
        sar_person_id=put(uuidgen(), $uuid.);
        created_at_dttm=&starttime;
        last_updated_at_dttm=&starttime;
    run;

    proc sql;
        create table x_ubo_last as select x_ubo.* ,role_id.code as role_code
            from x_ubo left join reference_list role_id on x_ubo.role_id=
            role_id.code and role_id.list_nm="entity_person_role_type";
        ;
    quit;

    data x_ubo(keep=_all_);
        set x_ubo_last (drop=role_id rename=(role_code=role_id ) );

        /*length sar_phone_number_id  $32;*/
        sar_ubo_id=put(uuidgen(), $uuid.);
        created_at_dttm=&starttime;
        last_updated_at_dttm=&starttime;
    run;

    proc sql;
        create table x_signatory_last as select x_signatory.* ,role_id.code as
            role_code from x_signatory left join reference_list role_id on
            x_signatory.role_id=role_id.code and role_id.list_nm=
            "account_person_role_type";
        ;
    quit;

    data x_signatory (keep=_all_);
        set x_signatory_last(drop=role_id rename=(role_code=role_id ) );

        /*length sar_phone_number_id  $32;*/
        sar_signatory_id=put(uuidgen(), $uuid.);
        created_at_dttm=&starttime;
        last_updated_at_dttm=&starttime;
    run;

    proc sql;

        create table x_identification_last as select x_person_identification.*
            ,identification_type.code as id_type ,issuing_country.code as
            country_code from x_person_identification left join reference_list
            identification_type on x_person_identification.identification_type=
            identification_type.code and identification_type.list_nm=
            "identifier_type" left join reference_list issuing_country on
            x_person_identification.issuing_country=issuing_country.code and
            issuing_country.list_nm="country" ;

    quit;

    data x_person_identification (keep=_all_);

        set x_identification_last(drop=identification_type issuing_country
            rename=(id_type=identification_type country_code=issuing_country )
            );

        /*length sar_person_identification_id  $32;*/
        sar_person_identification_id=put(uuidgen(), $uuid.);
        created_at_dttm=&starttime;
        last_updated_at_dttm=&starttime;
    run;

    %lap(reference mapping);

    %let types=person, company, account, transaction, signatory, ubo, address,
        phone_number, person_identification;

    %do i=1 %to 9;
        %let type=%scan("&types", &i, ",");
        %put AA:&type;

        %if %sysfunc(exist(x_&type)) %then %do;

            %if x_&type eq x_transaction %then %do;

                %if &report_code eq AIFT or &report_code eq HRC or &report_code
                    eq ITR or &report_code eq PSTR or &report_code eq ECDDT or
                    &report_code eq STR %then %do;

                    proc append base=pgsql.sar_&type data=x_&type force;
                    run;

                %end;
            %end;
            %else %do;

                proc append base=pgsql.sar_&type data=x_&type force;
                run;

            %end;
        %end;
        %lap(write sar_&type);
    %end;
%mend;

%sar;

/* DELETE LOCK */
proc http url="&unlockUrl" proxyhost="" out=resp5c method="delete"
    ct="application/json; text/plain" oauth_bearer=sas_services;
    debug level=2;
quit;

%lap(unlock document);
%put NOTE: [timing] total: %sysfunc(putn(&lapTotal, 8.2)) seconds;

%let endTime=%sysfunc(datetime());
%let elapsedTime=%sysevalf(&endTime - &startTime);
%put NOTE: Elapsed Time: %sysfunc(putn(&elapsedTime, 8.2)) seconds;
