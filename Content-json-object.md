Website wants a recommendation system, they need to provide us content via [API](https://github.com/datanee/racontent/wiki/Website-provides-content#content-api). This page describes the content object in [API result](https://github.com/datanee/racontent/wiki/Website-provides-content#3-apis-result-can-be-empty).

# Object fields
```
# REQUIRED FIELDS, MUST BE NOT NULL
	String url;		// NOT NULL
	String title;		// NOT NULL
	String content;		// NOT NULL, it's ok if it contains html tags
	String created_time;	// NOT NULL, must be ISO format yyyy-MM-ddTHH:mm:ssZ

# OPTIONAL FIELDS, MORE IS BETTER
	String image;		// image of the content
	String description;	// short description for the content
	String[] keywords;	// list of content keywords
	String[] categories;	// list of content categories
	Integer popularity;	// an integer number present page views or visit count..
```

There are 4 fields must not be null or empty. Other fields can be missed, null or empty.

**created_time** field must be presented in [our date time format](https://github.com/datanee/racontent/wiki/Date-time-format) (ISO 8601)

**Note**: you can add more fields that you think it's useful for recommendation. Please notice us in that case.

# Json content object

At least 4 fields were required (see at minimum object example).

But we highly recommend providing us more fields if you can, it performs better quality of recommendation (see full json object example)

### Full json object example (recommended)

**We recommend providing this for better quality of recommendation**
```
{
  "url": "http://songmoi.vn/doi-song-am-thuc/ca-phe-va-tinh",
  "title": "Cà phê và tình",
  "content": "Nhìn dòng người hối hả ngược xuôi, tự nhiên thấy cà phê sao giống với chuyện tình, chuyện đời quá đỗi…",
  "created_time": "2016-08-19T16:50:34Z",
  "image": "http://songmoi.vn/sites/default/files/imagecache/173_107/ca-phe-anh-1.jpg",
  "description": "Hương cà phê đắng thơm, đọng ngay đầu lưỡi, uống vào một sớm đẹp trời Sài Gòn",
  "keywords": [
    "ẩm thực",
    "bạc sỉu",
    "cà phê trứng",
    "cà phê Việt",
    "cà phê đá"
  ],
  "categories": [
    "ĐỜI SỐNG",
    "ĐỜI SỐNG - ẨM THỰC"
  ],
  "popularity": 100
}
```

### Minimum json object example

Mininum json object contains at least [url, title, content, create_time] fields.
```
{
  "url": "http://songmoi.vn/doi-song-am-thuc/ca-phe-va-tinh",
  "title": "Cà phê và tình",
  "content": "Nhìn dòng người hối hả ngược xuôi, tự nhiên thấy cà phê sao giống với chuyện tình, chuyện đời quá đỗi…",
  "created_time": "2016-08-19T16:50:34Z"
}
```