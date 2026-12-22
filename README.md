/*========== 1. CHANGE THESE ==========*/
%let ora_path = your_tns;
%let ora_user = your_user;
%let ora_pass = your_password;
%let schema   = MY_SCHEMA;              /* view owner, uppercase */
%let view     = MY_VIEW;                /* view name, uppercase  */
%let outfile  = /your/path/&view..sql;  /* a folder you can write to */

/*========== 2. CONNECT ==========*/
libname ora oracle path="&ora_path" schema="&schema"
        user="&ora_user" password="&ora_pass"
        dbmax_text=32767;

/* Single-quoted versions for Oracle */
%let schema_q = %sysfunc(quote(&schema,%str(%')));
%let view_q   = %sysfunc(quote(&view,%str(%')));

/*========== 3. GET THE VIEW CODE ==========*/
%let found = 0;

proc sql;
  connect using ora as o;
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
    %put ERROR: &schema..&view was not found, or your Oracle user has no access to it.;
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

  %put NOTE: View code saved to &outfile;
%mend write_view;

%write_view

libname ora clear;
