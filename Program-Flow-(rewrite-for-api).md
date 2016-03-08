

List of Contests (update details if need be).

List of Entries in a particular contest

Api Call: get list of entries (500)

Iterate through entries, if in API group then update, otherwise add to list of 'needs update'




Example Response:

    HTTP/1.1 200 OK
    Accept-Ranges: bytes
    Cache-Control: private, max-age=1800
    Connection: keep-alive
    Content-Encoding: gzip
    Content-Length: 36975
    Content-Type: application/json;charset=UTF-8
    Cookie: unset
    Date: Tue, 08 Mar 2016 17:24:55 GMT
    Fastly-Debug-Digest: 795edb55913ed96e40a4569382ddf8b838a33c8ce0e2babc2
    P3p: IDC DSP COR CURa ADMa OUR IND PHY ONL COM STA
    Server: Mashape/5.0.6
    Vary: Accept-Encoding
    Via: 1.1 varnish, 1.1 varnish
    X-Cache: MISS, MISS
    X-Cache-Hits: 0, 0
    X-Served-By: cache-dfw1824-DFW, cache-iad2139-IAD
    {
     "items": [
      {
      "id": "E0FPQF4GXPEXCFI05C",
      "url": "/community/iPod/",
      "title": "iPod",
      "author": "Pacca",
      "publishDate": "Wed Jan 31 12:54:47 PST 2007",
      "imageUrl": "http://www.instructables.com/static/defaultIMG/default.SQUARE2.png",
      "square3Url": "http://www.instructables.com/static/defaultIMG/default.SQUARE3.png",
      "rectangle1Url": "http://www.instructables.com/static/defaultIMG/default.RECTANGLE1.png",
      "featured": false,
      "views": 145
      },
      {
      "id": "E0NW9O5A6OEZ7BDB12",
      "url": "/community/lancer/",
      "title": "lancer",
      "author": "Z-and-B-inc",
      "publishDate": "Wed Mar 14 17:05:42 PDT 2007",
      "imageUrl": "http://www.instructables.com/static/defaultIMG/default.SQUARE2.png",
      "square3Url": "http://www.instructables.com/static/defaultIMG/default.SQUARE3.png",
      "rectangle1Url": "http://www.instructables.com/static/defaultIMG/default.RECTANGLE1.png",
      "featured": false,
      "views": 54
      }
     }