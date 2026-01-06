__CORS Vulnerability Checker__

__Description__

This Python script checks for CORS (Cross-Origin Resource Sharing) vulnerability in a list of URLs by sending OPTIONS requests with a specified origin header. It then prints the result for each URL, indicating whether CORS is enabled and the Access-Control-Allow-Origin header value.

**Requirements**

> Python 3.x

> Requests library (pip install requests)

**Clone the repository:**

1. git clone https://github.com/bharatbandaru/cors-vulnerability-checker.git
   
__Navigate to the project directory:__

2. cd cors-vulnerability-checker

Create a text file containing a list of URLs to check, with one URL per line. Save this file as **urls.txt**.

__Run the script using Python:__

python cors_checker.py -l urls.txt

Replace **urls.txt** with the actual filename if you named the file differently.

**Example**

Suppose you have a file urls.txt containing the following URLs:

https://example.com/endpoint1

https://example.com/endpoint2

https://example.com/endpoint3

Running the script will produce __output__ like this:

https://example.com/endpoint1: Access-Control-Allow-Origin: http://hello.com

https://example.com/endpoint2: Access-Control-Allow-Origin: http://hello.com

https://example.com/endpoint3: Access-Control-Allow-Origin: http://hello.com

__License__

This project is licensed under the MIT License. See the LICENSE file for details.

__Contributing__

Contributions are welcome! If you have any suggestions or find any issues, please feel free to open an issue or submit a pull request.

__Acknowledgements__

Requests Library: Thank you to the developers of the requests library for providing an easy-to-use interface for making HTTP requests in Python.
