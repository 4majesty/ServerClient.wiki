## Client
1. `boolean create(String remotePath, boolean isDir)`

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 创建文件夹或者目录，返回操作是否成功。

2. `boolean delete(String remotePath)`

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 删除文件夹或者目录，返回操作是否成功。

3. `void upload(String localPath, String remotePath)`

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 从remotePath下载文件到localPath。下载是异步的。

4. `void download(String localPath, String remotePath)`

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 从localPath上传文件到remotePath。上传时异步的。

5. `List<RemoteFileInfo> getRemoteFileInfo(String remotePath)`

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 获取目录remotePath的信息。

6. `float getUploadRate()`

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 获取上传进比例。

7. `float getDownloadRate()`

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 获取下载进比例。