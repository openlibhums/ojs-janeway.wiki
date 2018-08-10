This is an example on an in_review request output:

```
[
  {
    "ojs_id": "1",
    "title": "Test Article",
    "abstract": "Test",
    "section": "Articles",
    "language": "en",
    "date_submitted": "2018-08-10 12:31:17",
    "keywords": "",
    "manuscript_file_url": "http://localhost:8001/index.php/test/editor/downloadFile/1/1",
    "review_file_url": "http://localhost:8001/index.php/test/editor/downloadFile/1/2",
    "supp_files": [
      
    ],
    "correspondence_author": "ajrbyers@gmail.com",
    "authors": [
      {
        "first_name": "Andy",
        "last_name": "Byers",
        "email": "ajrbyers@gmail.com",
        "bio": "fdgfdgfdgdgfg",
        "affiliation": "",
        "country": "AL"
      }
    ],
    "reviews": [
      {
        "date_requested": "2018-08-10 12:35:08",
        "date_due": "2018-09-07 00:00:00",
        "date_confirmed": "2018-08-10 12:35:12",
        "declined": "0",
        "date_acknowledged": "2018-08-10 12:36:04",
        "recommendation": "1",
        "date_complete": "2018-08-10 12:35:41",
        "comments": "2018-08-10 12:35:34 - rgdrgrdg\n\n2018-08-10 12:35:34 - dgdrgrg\n\n",
        "first_name": "ajrbyers",
        "last_name": "",
        "email": "ajrbyers@gmail.com"
      }
    ],
    "layout": {
      "notified": "",
      "underway": "",
      "complete": "",
      "galleys": [
        
      ]
    }
  }
]
```

This is an example for an article in editing:
```
[
  {
    "ojs_id": "3",
    "title": "Editing Article",
    "abstract": "This article is in editing.",
    "section": "Articles",
    "language": "en",
    "date_submitted": "2018-08-10 12:42:27",
    "keywords": "",
    "manuscript_file_url": "http://localhost:8001/index.php/test/editor/downloadFile/3/3",
    "review_file_url": "http://localhost:8001/index.php/test/editor/downloadFile/3/4",
    "supp_files": [
      
    ],
    "correspondence_author": "ajrbyers@gmail.com",
    "authors": [
      {
        "first_name": "Andrew",
        "last_name": "Byers",
        "email": "ajrbyers@gmail.com",
        "bio": "",
        "affiliation": "",
        "country": "GB"
      }
    ],
    "reviews": [
      
    ],
    "copyediting": {
      "initial": {
        "email": "ajrbyers@gmail.com",
        "first_name": "ajrbyers",
        "last_name": "",
        "notified": "2018-08-10 16:11:34",
        "underway": "2018-08-10 16:11:43",
        "complete": "2018-08-10 16:11:59",
        "file": "http://localhost:8001/index.php/test/editor/downloadFile/3/8"
      },
      "author": {
        "notified": "2018-08-10 16:12:12",
        "underway": "2018-08-10 16:12:21",
        "complete": "2018-08-10 16:12:33",
        "file": "http://localhost:8001/index.php/test/editor/downloadFile/3/9"
      },
      "final": {
        "notified": "2018-08-10 16:12:40",
        "underway": "2018-08-10 16:12:46",
        "complete": "2018-08-10 16:12:58",
        "file": "http://localhost:8001/index.php/test/editor/downloadFile/3/10"
      }
    },
    "layout": {
      "notified": "2018-08-10 16:13:11",
      "underway": "2018-08-10 16:13:17",
      "complete": "2018-08-10 16:13:25",
      "email": "ajrbyers@gmail.com",
      "galleys": [
        {
          "label": "PDF",
          "file": "http://localhost:8001/index.php/test/editor/downloadFile/3/12"
        }
      ]
    }
  }
]
```

Published article sample:
```
[
  {
    "ojs_id": "2",
    "title": "Published Article",
    "abstract": "This article has been published.",
    "section": "Articles",
    "language": "en",
    "date_submitted": "2018-08-10 12:45:06",
    "keywords": "",
    "manuscript_file_url": "http://localhost:8001/index.php/test/editor/downloadFile/2/5",
    "review_file_url": "http://localhost:8001/index.php/test/editor/downloadFile/2/7",
    "supp_files": [
      {
        "url": "http://localhost:8001/index.php/test/article/downloadSuppFile/2/1",
        "title": "Untitled"
      }
    ],
    "correspondence_author": "ajrbyers@gmail.com",
    "authors": [
      {
        "first_name": "Andrew",
        "last_name": "Byers",
        "email": "ajrbyers@gmail.com",
        "bio": "",
        "affiliation": "sdfsdfsdf",
        "country": "GB"
      }
    ],
    "reviews": [
      
    ],
    "layout": {
      "notified": "",
      "underway": "",
      "complete": "",
      "galleys": [
        {
          "label": "PDF",
          "file": "http://localhost:8001/index.php/test/editor/downloadFile/2/14"
        }
      ]
    },
    "publication": {
      "issue_title": "Test Issue",
      "issue_volume": "1",
      "issue_number": "1",
      "issue_year": "2018",
      "date_published": "2018-08-07 00:00:00"
    }
  }
]
```