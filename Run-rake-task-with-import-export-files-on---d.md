# Run rake task with import/export files on -d

01.  Move import file to a tmp dir within the project folder.  Then rename the import file so that there are no spaces or simply rename it to what is specified in the rake task file.
02.  In terminal, navigate to the directory containing the import file, then  
    %chmod 777 file_name    (gives you full permissions to the file)
03.  %scp tmp/import_file_name.xml cwf-d.obis.musc.edu:/home/your_net_id    (secure copy the xml file up to the testing server)
04.  %ssh cwf-d.obis.musc.edu    (gets you onto the server)
05.  %sudo mv import_file_name.xml /var/www/rails/fulfillment/current/tmp    (cd into current dir)
06.  %RAILS_ENV=testing bundle exec rake rake_task_name    (runs the rake task)
07.  %exit    (go back into your home directory)
08.  %sudo mv /var/www/rails/fulfillment/current/tmp/report_file_name.csv /home/your_net_id (move the csv that was generated back into your home directory)
09.  %scp cwf-d.obis.musc.edu:report_file_name.csv report_file_name.csv    (now that you are back on local you need to secure copy the report file back down from the server)
10.  If necessary, upload report file to story on Pivotal

