Proposed python aliases over different use cases for `RasterSource`.

## Reading a single file

In this context, user expects a multiband file to produce one column per band. 

~~`spark.read.geotiff(str)` - read a geotiff from uri or file path~~

~~`spark.read.gdal(str)` - read a binary format that gdal can open from uri or file; possibly in this case checking that GDAL is available~~

`spark.read.raster(str)` or `list(str)` - pretty much the same as `gdal` pass in any uri.

## Reading many files from `list`

For a list of strings passed into any of these, expect to get the rows from all tiles stacked (a "tall" data frame). In this case there would be either an assumption about single-band or a band index param.

`spark.read.raster([str, str, ...])` 

It probably makes sense to provide the `geotiff` and `gdal` aliases here.

## Reading many files from `dict`

Dict provides a way to align multiple single-band files. This is a pattern we are already using in draft docs so it makes sense. The keys of the dict become the tile column names. So this results in a "wide" data frame.

`spark.read.raster(dict(str=str, str=str, ...))`

Example

`spark.read.raster({'red': '/data/B01.tif', 'green': '/data/B02.tif'})`

~~This could also be provided for `geotiff` and `gdal` aliases and would make sense for many use cases.~~

> _Question_:
> Is the purpose of this path to save the user from having to go the extra step of instantiating
> a Spark or Pandas DataFrame?

## Reading many files from a (Geo)Pandas (Geo)DataFrame 

Python API should anticipate receiving a Pandas DataFrame or GeoPandas GeoDataFrame. If the Scala API expects a Spark DF we can simply `spark.createDataFrame(pandas_df)` on the python side and pass it along.

Example:

`spark.read.raster_catalog(df, catalog_col_names=['red', 'nir', 'swir22'])`

As noted in [#168](https://github.com/locationtech/rasterframes/issues/168) important to pass along columns not in the `uri_columns`. Currently uri_columns is named `catalog_col_names`; but that becomes ambiguous if we fix 168; other alternatives are raster_uri_columns, raster_pointers, ?? 


## Reading from pds catalogs

**TODO** could use some more thought about if/how to align the pds data catalogs to the above catalog. 
