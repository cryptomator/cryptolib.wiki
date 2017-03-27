# Required key length not supported

CryptoLib utilizes the JCE library for certain cryptographic operations. If you're using Oracle Java 7 or 8, there might be a restriction in the maximum allowed key length, that lead to the following exception during the initialization of CryptoLib, as CryptoLib requires keys of a size that exceed these limits:

```
Required key length not supported.
```

# How to solve this

If you see this exception, you simply need to install the _Unlimited Strength Jurisdiction Policy Files_ using _one_ of the following methods:

* Either download the Unlimited Strength Jurisdiction Policy Files [for Java 7](http://www.oracle.com/technetwork/java/javase/downloads/jce-7-download-432124.html) or [Java 8](http://www.oracle.com/technetwork/java/javase/downloads/jce8-download-2133166.html) and install as described in the embedded `README.txt`
* Or (for Ubuntu users): If you have Oracle Java installed via `ppa:webupd8team` you can simply `sudo apt-get install oracle-java8-unlimited-jce-policy` (or `sudo apt-get install oracle-java7-unlimited-jce-policy`)