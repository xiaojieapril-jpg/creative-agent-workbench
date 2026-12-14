# V2.1 独立生图调度
主控读取完整规范，图像执行者仅接收单图任务包：asset_kind、aspect_ratio、visual_brief、character_lock、reference_ids、exact_labels、negative_constraints。严禁输入项目进度、其他交付清单、历史错误总览。参考图须真实可读。依次故事图、A/B设定图、游戏图，先通过身份参考验收。每张独立生成、检查、归档、保存检查点。同一上下文连续输出总览则停止该上下文，切换真实新对话或独立请求；每图每轮额外重试最多2次。不能证明上下文隔离则记录UNVERIFIED，不声称建立独立Worker。无原子锁仅串行运行。单套闭环未验证不得启用批量定时生产。已有作品保持原视觉和作品版本，单独记录执行协议版本。
