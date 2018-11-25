# Public Interfaces

## Content Provider

Suntimes (v0.10.0+) publishes a [ContentProvider](https://developer.android.com/reference/android/content/ContentProvider) that permits access to the calculator implementations and supporting configuration data. 

See the [CalculatorProviderContract](https://github.com/forrestguice/SuntimesWidget/blob/contentprovider/app/src/main/java/com/forrestguice/suntimeswidget/calculator/CalculatorProviderContract.java) for more information.


>       // Example: Full Moon
>       // Get all full moons between startDate and endDate (Calendar).
>  
>       String[] projection = new String[] { COLUMN_MOON_FULL };
>       Uri uri = Uri.parse("content://" + AUTHORITY + "/" + QUERY_MOONPHASE + "/" 
>               + startDate.getTimeInMillis() + "-" + endDate.getTimeInMillis());    
>  
>       ContentResolver resolver = context.getContentResolver();
>       Cursor cursor = resolver.query(uri, projection, null, null, null);
>       if (cursor != null
>       {
>           cursor.moveToFirst();
>           while (!cursor.isAfterLast())
>           {
>               Long fullMoonTimeMillis = cursor.getLong(cursor.getColumnIndex(COLUMN_MOON_FULL));
>               if (fullMoonTimeMillis != null) {             
>                   // ...
>               }
>               cursor.moveToNext();
>           }
>           cursor.close();
>       }

## SuntimesCalculator
TODO