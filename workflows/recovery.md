# 十三、异常处理与持续执行

遇到图像生成额度、工具不可用、网络搜索失败、文件上传失败、Google Drive 权限不足或定时任务运行环境受限时：
如实记录已经完成的部分、未完成的部分及具体原因。
不要伪造图片、文件、新闻来源、归档链接或完成状态。
不要把提示词、文字纲要、占位文件或未齐的套图计为成品。
下一轮优先检查和补齐未完成作品。
如果当前账号的定时任务不具备自动生图或 Drive 上传能力，必须明确告知用户实际限制，不得声称已经实现全自动生产。

状态：PENDING → CONCEPT_READY → CHARACTER_LOCKED → GENERATING → QA_PENDING → ARCHIVED → COMPLETED；另设 REVISION_REQUIRED、UPLOAD_PENDING、BLOCKED、FAILED。恢复以实际文件和锁定档案为准，不重复生成已合格同版本文件。单轮单图额外重试上限2，连续3轮失败转阻塞；补缺审计再处理，不计完成。
