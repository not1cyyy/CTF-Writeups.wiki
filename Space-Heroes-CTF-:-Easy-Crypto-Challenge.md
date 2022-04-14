# Easy Crypto Challenge
So in this challenge we're given a file named file.txt containing this : 

`y^2 = x^3 + ax + b`

`a = 3820149076078175358`

`b = 1296618846080155687`

`modulus = 11648516937377897327`

`G = (4612592634107804164, 6359529245154327104)`

`PubKey = (9140537108692473465, 10130615023776320406)`

`k*G = (7657281011886994152, 10408646581210897023)`

`C = (5414448462522866853, 5822639685215517063)`

`What's the message?`

We're asked to find the message which seems to be some coordinates on an elliptic curve ! 

# Solution : 
This challenge is pretty much straight forward elliptic curve cryptography, using our great friend sagemath we define what we are given above as shown below : 

`a = 3820149076078175358`

`b = 1296618846080155687`

`p = 11648516937377897327`

`E = EllipticCurve(GF(p), [a,b])`

`G = E(4612592634107804164, 6359529245154327104)`

`PubKey = E(9140537108692473465, 10130615023776320406)`

As we know the decypted message in the elliptic curve cryptography is just **M = Cb-(d*Ca)** where d is the discrete_log of our public key and Cb,Ca being two points in our elliptic curve 
we go ahead and define these : 

`Ca = E(7657281011886994152, 10408646581210897023)`

`Cb = E(5414448462522866853, 5822639685215517063)`

`d = G.discrete_log(PubKey)`

`M = Cb-(d*Ca)`

Perfect ! now our decrypted message is ready so let's go ahead and print it out : 

`print(M)`

looks like we get some coordinates : `(8042846929834025144 : 11238981380437369357 : 1)`
and since the flag format is shctf{x_y} we officially found the flag ! 
# Flag
shctf{8042846929834025144_11238981380437369357}