
- In cloud services major vulnerabilities lie in  the `S3 buckets` (AWS), `blobs` (Azure), `cloud storage` (GCP), which can be accessed without authentication if configured incorrectly.


#### 1. Company Hosted Servers

- `for i in $(cat subdomainlist);do host $i | grep "has address" | grep inlanefreight.com | cut -d" " -f1,4;done`

- Usually cloud storage instances should show up in DNS search 
	Eg:- `s3-website-us-west-2.amazonaws.com 10.129.95.250

#### 2. Google Search for AWS

- Another way to find cloud storages are Google Dorks : - inurl: and intext:
  
  `intext:inlanefrieght inurl:amazonaws.com`

#### 3. Google Search for Azure

  `intext:inlanefreight inurl: blob.core:windows.net`

##### 4.  GrayHatWarfare Results

- Another very useful provider is [GrayHatWarfare](https://buckets.grayhatwarfare.com). We can do many different searches, discover AWS, Azure, and GCP cloud storage, and even sort and filter by file format.

- Therefore, once we have found them through Google, we can also search for them on GrayHatWarefare and passively discover what files are stored on the given cloud storage.

##### 5. Domain.Glass 
Third-party providers such as [domain.glass](https://domain.glass) can also tell us a lot about the company's infrastructure.

##### 6. Private & Public SSH Keys Leaked

Sometimes when employees are overworked or under high pressure, mistakes can be fatal for the entire company. These errors can even lead to SSH private keys being leaked, which anyone can download and log onto one or even more machines in the company without using a password.
 
