# 5a_Create_Socket_for_HTTP_for_webpage_upload_and_download
## AIM :
To write a PYTHON program for socket for HTTP for web page upload and download
## Algorithm

1.Start the program.
<BR>
2.Get the frame size from the user
<BR>
3.To create the frame based on the user request.
<BR>
4.To send frames to server from the client side.
<BR>
5.If your frames reach the server it will send ACK signal to client otherwise it will send NACK signal to client.
<BR>
6.Stop the program
<BR>
## Program 
~~~
import socket

s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)

host = "example.com"
port = 80

s.connect((host, port))

request = "GET / HTTP/1.1\r\nHost: example.com\r\nConnection: close\r\n\r\n"

s.send(request.encode())

response = s.recv(4096).decode(errors="replace")

print("HTTP Response:")
print(response)

s.close()
~~~
~~~
import socket

s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)

host = "example.com"
port = 80

s.connect((host, port))

request = "GET / HTTP/1.1\r\nHost: example.com\r\nConnection: close\r\n\r\n"

s.send(request.encode())

response = s.recv(4096).decode(errors="replace")

print("HTTP Response:")
print(response)

s.close()
~~~
## OUTPUT
<img width="737" height="147" alt="Screenshot 2026-12-03 141636" src="https://github.com/user-attachments/assets/afa12567-eb1a-4db5-8c11-a00a644bda1f" />
<img width="686" height="97" alt="Screenshot 2026-12-03 141643" src="https://github.com/user-attachments/assets/77a24051-741e-4d73-9915-937e9e3c2fde" />

## Result
Thus the socket for HTTP for web page upload and download created and Executed
