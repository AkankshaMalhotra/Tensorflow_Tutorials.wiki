Welcome to the Tensorflow_Tutorials wiki!

##Ques: What is the difference between Numpy mean and Tf.reduce_mean:
 
They are two differences between reduce_mean and numpy.mean.
The first difference is when we use the numpy.mean it is calculated immediately but tf.reduce mean would be calculated only when the session gets started:
The second difference is when we use integer array with numpy.mean, it returns a float value. But with tf.reduce_mean, it returns int value.

npMean = np.mean(c)  

print(npMean+1)  


tfMean = tf.reduce_mean(c)  

Add = tfMean + 1  

with tf.Session() as sess:  

    result = sess.run(Add)  

    print(result)  

for c=[10,11]  

result:  

11.5  

11  

for c=[10,11.5]  

result:  

11.5  

11.5