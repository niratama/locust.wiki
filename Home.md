## 改造点

* events.requestでリクエストごとの情報をとれるようにした
    * SlaveからMasterにもちゃんと送る
* `--skip-reset`オプション設定時にhatching終わったときのリセットをしないようにした

## events.requestの使用例

```
from locust import HttpLocust, TaskSet, events, task
import logging
import json

logger = logging.getLogger(__name__)

def output_request_log(data):
    logger.info(json.dumps(data))

events.request += output_request_log

class UserBehavior(TaskSet):
    @task
    def index(self):
        self.client.get("/")

class WebsiteUser(HttpLocust):
    task_set = UserBehavior
    min_wait=5000
    max_wait=9000
```
