Welcome to the open_cut wiki!

gdal line:
`ogr2ogr -overwrite -update PG:"host=111.111.111.111 dbname=baza user=postgres password=*****" -f "MSSQLSpatial" "MSSQL:server=server\SQLEXPRESS;database=db;trusted_connection=yes;tables=dbo.*" -lco OVERWRITE=yes -lco SCHEMA=mssql11 -lco "GEOM_TYPE=geometry" -a_srs EPSG:3765 -progress`