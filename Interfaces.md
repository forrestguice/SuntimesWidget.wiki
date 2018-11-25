# Public Interfaces

## Content Provider
A [ContentProvider](https://developer.android.com/guide/topics/providers/content-providers) permits outside access to implementations of the SuntimesCalculator interface (and supporting configuration data); _since v0.10.0_.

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