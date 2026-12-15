#人工智能机会搜寻器
Description AI 自动商业机会扫描器
导入json
导入re
导入html
导入urllib.request 的文件
从pathlib导入路径
从日期时间导入日期时间，时区

base="https://hacker-news.firebaseio.com/v0"

KEYWORDS = {
"求工具":["查找工具"，"任何工具"，"用于的工具"],
    "效率痛点": [“手动”、“繁琐”、“耗时”、
"复制粘贴"，"电子表格"],
    "自动化需求": [“自动化”、“自动化”、“重复”],
    "付费信号": ["愿意支付"，"支付"，"太贵"],
    "产品缺口": ["缺少特征"，"希望有"，
"不支持"]
}

Def fetch(url)：
req=urllib.request.Request(
URL，header={"用户代理"："AI-Opportunity-Hunter/1.0"}
    )
以urllib.request.urlopen(req，timeout=20)作为响应：
返回json.loads(Response.read().decode("utf-8"))

Def clean(文本)：
text=re(r”<[^>]*>"，""，文本或"")
return re.sub(r"\s+"，""，html.unescape(文本)).strip()

Def分析(文本)：
text=text.lower()
信号=[]
分数=0

    对于名称，KEYWORDS.items()中的单词：
    found=[如果文本中有单词，则以单词表示单词]
    如果找到：
    signals.append(名称)
    评分+=min(len(found)，2)*(
    3如果name=="付费信号"else2
            )

    返回分数，信号

Def main()：
IDs=fetch(BASE+"/askstories.json")[:30]
结果=[]

    对于id中的item_id：
    尝试：
    对于一个小程序,

    如果不是story或story.get(“删除”)：
    继续

    title=clean(story.get("title"，""))
    备注=[]

    对于(story.Get("children")或[])[：3]中的comment_id：
    尝试：
    comment=fetch(
    F"{BASE}/item/{comment_id}.json"
                    )
    如果comment和comment.get(“文本”)：
    comments.append(清除(comment["text"]))
    例外：
    通过

    content=title+""+"".join(注释)
    分数，信号=分析(内容)

    如果评分>=2：
    人工智能机会搜寻器
    "title"：标题，
    "score"：分数，
    “信号”：信号，
    "url"：f"https://news.ycombinator.com/item?id={item_id}"，
    "comments"：注释
                })

    例外为错误：
    print("跳过帖子"，item_id，error)

    results.sort(key=lambda x:x["score"]，reverse=True)

    报告=[
    "#AI夜间机会报告"，
        "",
        "生成时间：" + datetime.now(timezone.utc).isoformat(),
        "",
    F"候选线索数量：{len(results)}"，
        "",
        "> 关键词评分仅用于初筛，不代表真实商业机会。",
        ""
    ]

    for index, item in enumerate(results[:15], 1):
    报告+=[
            f"## {index}. {item['title']}",
    f"-初筛分数：{item['score']}"，
            f"- 需求信号：{'、'.join(item['signals'])}",
            f"- 原始讨论：{item['url']}",
            "- 评论摘录："
        ]

    对于项目["comments"][：2]中的注释：
    report.append("-"+注释[：400])

    report.append("")

    没有任何其他数据.
    路径("reports/latest.md").write_text(
    "\n".join(报表)，编码="utf-8"
    )

    print("扫描完成，候选线索：", len(results))

如果__姓名__ == "__主要的__":
主要的()
