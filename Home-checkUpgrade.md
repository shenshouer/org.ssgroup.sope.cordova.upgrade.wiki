Welcome to the org.ssgroup.sope.cordova.upgrade wiki!
 
版本更新是否需要回调函数？
CDVPluginResult* pluginResult = [CDVPluginResult resultWithStatus:CDVCommandStatus_OK messageAsString:version];
    [self.commandDelegate sendPluginResult:pluginResult callbackId:callbackId];