Welcome to the helios wiki!

Tests are defined in the Tests directory.
example.py is an testcase that exercises a REST api endpoint.


In the SetUp section, a rest end point object is instantiated.

The tests, ie Test1 etc, run methods in the http_restapi class against the rest endpoint.
REST endpoint object instantiation. 

config is the the config parms in the conf/config.yaml file.


    self.restendpoint1 = HTTP_restapi('target1',config)
