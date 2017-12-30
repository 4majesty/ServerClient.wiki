# Interface
## Client
1. `boolean create(String remotePath, boolean isDir)`

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 创建文件夹或者目录

2. `boolean delete(String remotePath)`

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 删除文件夹或者目录

3. `boolean upload(String localPath, String remotePath)`

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 从remotePath下载文件到localPath。下载行为时异步的。

4. `List<RemoteFileInfo> getRemoteFileInfo(String remotePath)`

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 获取目录remotePath的信息。

5. `float getUploadRate()`

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 获取上传进比例。

6. `float getDownloadRate()`

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 获取下载进比例。