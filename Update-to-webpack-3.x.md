#### 1、DeprecationWarning: Chunk.modules is deprecated. Use Chunk.getNumberOfModules/mapModules/forEachModule/containsModule instead. 
错误是由于 extract-text-webpack-plugin 引起，由于webpack升级到3.0之后，改变了引入extract-text-webpack-plugin参数的形式， 解决方案 升级 webpack@3.1.0 + extract-text-webpack-plugin@3.0.0, 同时更改extract-text-webpack-plugin参数方式


#### 2、svg-sprite-loader Exception: 2 rules applies to svg
除了配置loader以外，还需要配置插件。
 
