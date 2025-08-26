This project is about predicting taxi prices from given set of datas .

columns of the data include 1.vendor id 2.tpep_pickup_datetime 3.tpep_dropoff_datetime 4.passenger_count 5. trip_distance 6.RatecodeID 7.store_and_fwd_flag 8.PULocationID 9.DOLocationID 10.payment_type 11.extra 12.tip_amount 13.tolls_amount 14.improvement_surcharge 15.total_amount 16.congestion_surcharge 17.Airport_fee



For better selection of features we have dropped some of the columns like vendor id, tpep_pickup_datetime,tpep_dropoff_datetime,store_and_fwd_flag,payment_type,extra,tip_amount,improvement_surcharge,congestion_surcharge 



Based on the above data our model will predict how much will be the taxi fare for the distance given.
Process of operations

1.	Loading the data into a dataFrame
2.	cleaning the data and filling missing values
3.	seperating target and features
4.	seperating testing and training data
5.	Training the model with training set
6.	predicting the model
7.	evaluating the model
8.	making the model predict with new set of unseen data

The model has been tested with UNSEEN set of datas and the prediction accuracy stands to 85 percentage approximately.
