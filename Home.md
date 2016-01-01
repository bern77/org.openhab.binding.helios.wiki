#Helios Binding for Modbus TCP#

##Configuration and Deployment##

Configuration in openhab.cfg:

    ############################### Helios Binding ########################################
    #
    helios:host=<ip-address>
    #helios:port=502
    #helios:unit=180
    #helios:startAddress=1

Folder `_release` contains the JAR of the actual plugin. It also contains sample configuration files (items, sitemap, ...) based on my personal configuration.

##Implementation##
The implementation is based on the [Helios Modbus Gateway TCP/IP](https://www.heliosventilatoren.de/mbv/kwl-modbus_gateway_82269_0714_d_e_f.pdf) specification.