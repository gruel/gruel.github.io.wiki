`import paramiko`

`host = "143.167.160.3"`

`port = 22`

`transport = paramiko.Transport((host, port))`

`transport.connect(username=username, password=password)`

`sftp = paramiko.SFTPClient.from_transport(transport)`

`sftp.listdir('disk2:[microct.data]')`

`sftp.listdir('/disk2/microct/data')`