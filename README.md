TASK: CHECK AND TREAT MISSING VALUE, DUPLICATES AND FORMATE OR DTYPES IN FEATURE


1. I had run df['feature_name'].isna().sum() command to find missing value and in CouponCode there were 309 missing values.As this was categorical feature i
should use mode but the coupon code feature cannot be filled be mode as in this customer is given benifit if i give mode value to every
missing value. Model will give wrong perdication. As it was never trained on a data where there is chance that customer had never taken an
coupon also coupon are given on the same conditions/requirment(eg:-  if customer buys product of above 10,000 they will get FREESHIP coupon)
, So Missing values were filled 'Not issued'.

2. Now for duplicate values I run the code df['feature_name'].duplicated().sum() i used sum for knowing total number of duplicate values in 
feature.

   A. Shipping_Address has almost half number of the duplicat values 545 and customer id are always different only 11 are repeated but as looking
      at the feature.In this feature there is no full address written only a 3 digit code and main st is given maybe this is Pin code or Area Code 
      that is why it is repeated.Removing this will lead to havey loss in the data but this will help us to find which area buys more product from 
      website.

   B. Only OrderID and TrackingNumber dose not have any duplicate values and if there will be any duplicate value in these 2 feature then we had
      to remove entrie row. also CustomerID is repeated that tell that some customer were satisfied with the product and they revisted website.

   C.Date,CustomerID,Product,Quantity,UnitPrice,ShippingAddress,PaymentMethod,OrderStatus,ItemsInCart,CouponCode,ReferralSource,TotalPrice 
     almost all the the features have been repeated but there is no problem with them because these all feature can be repeated.


3. In Data Types all the features are in correct data tyes
   
      Data Types used are :- Datatime64[ns],object,float64,int64
   
      I check data types using df.info() .
