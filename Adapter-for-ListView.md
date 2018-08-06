The following code was used to for an Adapter for my ListView within my Xamarin.Android app:

listAdapt = new ArrayAdapter<string>(this, Android.Resource.Layout.SimpleListItem1, scaleNames);
            ListView scaleList = (ListView)FindViewById<ListView>(Resource.Id.scalelist);
            scaleList.Adapter = listAdapt;