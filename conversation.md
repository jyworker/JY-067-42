# 修复 ChaiziSimilar.similar() 索引越界

> **Workspace:** /home/jiangyong/ws/bytedance/solo0601/JY-067/JY-067-42

---

**User**

ChaiziSimilar.similar()  中调用  ChaiziHelper.chai()  返回的  List<String>  直接取  get(0) ，当返回空列表时会抛出  IndexOutOfBoundsException 。请添加防御性检查，空列表时返回 0 分而非崩溃，并记录 WARN 级别日志。

**Assistant**

现在我可以看到问题了。在 [getSplitChars](file:///home/jiangyong/ws/bytedance/solo0601/JY-067/JY-067-42/src/main/java/com/github/houbb/nlp/hanzi/similar/support/similar/ChaiziSimilar.java#L67-L74) 方法中，第 71 行的 `stringList.get(0)` 会在 `ChaiziHelper.chai()` 返回空列表时抛出 `IndexOutOfBoundsException`。

我还会检查项目中日志的使用方式，以便遵循现有约定。

项目没有引入 slf4j 等日志框架。让我检查 `heaven` 库是否提供了日志工具。

项目没有现成的日志依赖。既然需要在没有日志框架的情况下记录 WARN 级别日志，我需要引入 slf4j。让我先确认 heaven 库是否传递依赖了 slf4j。

没有 slf4j 依赖。我需要在 pom.xml 中添加 slf4j-api 依赖，并在 ChaiziSimilar 中使用它。让我来实现修改。

看起来编辑破坏了格式，让我读取并修复 pom.xml。

pom.xml 修复好了。现在修改 `ChaiziSimilar.java`，添加防御性检查和 WARN 日志。

现在修改 `getSplitChars` 方法，添加空列表防御性检查：

现在当 `getSplitChars` 返回空 `char[]` 时，`similar` 方法中的循环 `minLen` 会是 0，`totalScore` 保持 0.0，最终返回 0 分。这正是我们期望的行为。

让我验证一下修改后的完整文件，然后编译验证：

`Collections` 导入没有用到，去掉它：

现在编译验证：

编译通过，没有任何错误。再跑一下测试确保没有回归：

编译和测试全部通过。以下是本次修改的总结：

---

## 修改内容

### 问题

[ChaiziSimilar.java](file:///home/jiangyong/ws/bytedance/solo0601/JY-067/JY-067-42/src/main/java/com/github/houbb/nlp/hanzi/similar/support/similar/ChaiziSimilar.java#L72-L83) 中 `getSplitChars()` 方法调用 `ChaiziHelper.chai()` 后直接对返回的 `List<String>` 执行 `get(0)`，当列表为空时会抛出 `IndexOutOfBoundsException`。

### 修复

1. **[ChaiziSimilar.java](file:///home/jiangyong/ws/bytedance/solo0601/JY-067/JY-067-42/src/main/java/com/github/houbb/nlp/hanzi/similar/support/similar/ChaiziSimilar.java#L72-L83)** — 在 `getSplitChars()` 中添加了防御性检查：
   - 当 `ChaiziHelper.chai()` 返回 `null` 或空列表时，记录 WARN 级别日志（包含出问题的字符信息），并返回空 `char[]` 而非崩溃
   - 返回空数组后，`similar()` 方法中 `minLen` 为 0，循环不执行，`totalScore` 保持 0.0，最终返回 0 分

2. **[pom.xml](file:///home/jiangyong/ws/bytedance/solo0601/JY-067/JY-067-42/pom.xml)** — 添加了 `slf4j-api` 1.7.36 依赖（项目原本没有日志框架依赖）

---

