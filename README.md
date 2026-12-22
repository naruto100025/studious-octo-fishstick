/*========== 1. CHANGE THIS ==========*/
%let view = MY_VIEW;

/* From your autoexec */
%let schema  = %upcase(&DB_COREVW_SCHEMA);
%let view    = %upcase(&view);
%let outfile = &SAS_CUST_ROOT/&view..sql;

/*========== 2. CONNECT ==========*/
libname oravw oracle path="&AML_PATH" schema="&schema"
        authdomain="&AUTHDOMAIN_COREVW"
        dbmax_text=32767;

%let schema_q = %sysfunc(quote(&schema,%str(%')));
%let view_q   = %sysfunc(quote(&view,%str(%')));

/*========== 3. LIST VIEWS + GET THE CODE ==========*/
%let found = 0;

proc sql;
  connect using oravw as o;

  /* All views in the schema, to find the exact name */
  create table work.view_list as
  select * from connection to o (
    select owner, view_name, text_length
    from   all_views
    where  owner = &schema_q
    order  by view_name
  );

  create table work.view_code as
  select * from connection to o (
    select owner, view_name, text_length, text
    from   all_views
    where  owner = &schema_q
    and    view_name = &view_q
  );
  %let found = &sqlobs;

  disconnect from o;
quit;

/*========== 4. WRITE TO LOG AND FILE ==========*/
%macro write_view;
  %if &found = 0 %then %do;
    %put ERROR: &schema..&view was not found. Check the names in WORK.VIEW_LIST.;
    %return;
  %end;

  data _null_;
    set work.view_code;
    len = lengthn(text);

    if text_length > 32767 then
      put "WARNING: the view is longer than 32767, so the code is cut off. " text_length=;

    /* Log */
    put "CREATE OR REPLACE VIEW &schema..&view AS";
    put text $varying32767. len;

    /* File */
    file "&outfile" lrecl=32767;
    put "CREATE OR REPLACE VIEW &schema..&view AS";
    put text $varying32767. len;
    put ";";
  run;
%mend write_view;

%write_view

libname oravw clear;
