# Before & After Examples (Bad AI Summary vs. Real Lecture)

Use these pairs to calibrate the exact feel of `lecture-skill`.

---

## Example 1 (Chinese — `classroom` style)

**Topic**: 解释什么是数据库里的「索引（Index）」，以及为什么不能给所有字段都建索引。

### ❌ Bad (Typical AI Summary — 正确但干巴，只看摘要没体感)
> 数据库索引是一种用于加速数据检索的数据结构（常见为 B+ 树）。其核心作用是减少全表扫描，提升查询效率。然而，索引并非越多越好：
> 1. **占用存储空间**：每个索引都需要额外的磁盘空间。
> 2. **降低写入性能**：每次 INSERT/UPDATE/DELETE 都需要同步维护索引结构。
> 3. **增加优化器负担**：过多索引会导致查询优化器选择执行计划耗时增加。
> 综上所述，应根据查询频率合理设计索引。

### ✅ Good (`lecture-skill` — 有铺垫、有画面、有废话缓冲、听完真懂)
> 先别急着去记什么“B+ 树”、“查询优化器”这些吓人的词。咱们先想一个你肯定干过的事：找书里的某一页。
>
> 假如我现在扔给你一本一千页的厚词典，但把最前面的目录全撕了，然后让你帮我找“索引”这个词在哪一页。你怎么办？没办法，只能从第一页哗啦哗啦往后翻，运气不好翻到第九百九十九页才找到。在数据库里，这就叫“全表扫描”——听着挺专业，其实就是硬翻。
>
> 那索引是干嘛的？说白了，就是把撕掉的目录重新给你粘回去。你先花两秒钟看目录，发现它在第 642 页，直接翻过去，完事儿。数据量一上百万，硬翻可能要十几秒，查目录只要几毫秒，这就是索引存在的全部意义。
>
> 说到这儿，你肯定会冒出一个特别自然的想法：既然目录这么好用，那我干脆给这本书做十套目录不就行了？按拼音排一套、按笔画排一套、按字数排一套、按出现频率再排一套，反正不管谁来查都能秒找到！
>
> 停一下，顺着这个思路想半秒：如果这本书以后再也不改了，那确实爽。可现实里的数据库不是死书，它每分每秒都在往里加新数据、改老数据。想象一下，我现在往书里插了一页新内容，或者删了两行字——糟糕了，刚才那十套目录全都对不上了。你每写一条新数据，数据库就得苦哈哈地把十套目录全部重新抄一遍、排一遍序。查的时候是快了，但写的时候直接卡死。而且这十套目录本身也厚得离谱，搞不好比正文还占地方。
>
> 所以你看，建索引从来不是一个“越多越好”的事，它本质上是在做一笔交易：你用“写入变慢一点、空间多占一点”的代价，去换“查询快很多”。高频查的字段，这笔买卖划算；几乎没人查的字段，给它建目录纯属给自己找罪受。

---

## Example 2 (English — `classroom` / `keynote` blend)

**Topic**: Explain what an API Rate Limiter does and why the "Token Bucket" algorithm works better than a simple fixed counter.

### ❌ Bad (Typical AI Summary)
> An API rate limiter controls incoming request traffic to prevent system overload. A Fixed Window Counter counts requests per time interval, but suffers from boundary burst issues. The Token Bucket algorithm solves this by refilling tokens at a steady rate up to a maximum capacity, allowing controlled bursts while maintaining an average rate limit.

### ✅ Good (`lecture-skill`)
> Before we draw any algorithms, picture running a tiny, popular bakery. You can realistically bake and hand out 60 croissants an hour. If 500 people shove through the door at the exact same second, you don't serve more croissants—your kitchen just catches fire and nobody gets anything. That's all a rate limiter is: a polite bouncer at the door making sure your server doesn't catch fire.
>
> Now, the first idea everyone comes up with is super simple. You say, "Okay, 60 requests per minute. Every time the clock hits `:00`, I reset my counter to zero." Sounds totally reasonable, right?
>
> Hold on—watch what happens at the edge of the minute. Suppose it's quiet all minute long, and then at 12:00:59, a user fires 60 requests. Your counter says, "Cool, 60 is within the limit." One second later, the clock ticks to 12:01:00. Your counter resets to zero—and the user immediately fires *another* 60 requests. Congratulations: you promised your server no more than 60 requests a minute, and it just got slammed with 120 requests in two seconds.
>
> That's why people love an idea called the **Token Bucket**. Forget clocks resetting on the minute. Instead, imagine a bucket sitting next to your door that holds at most, say, 10 tokens. Every second, a little machine drops one fresh token into the bucket; if the bucket's already full, the extra token just falls on the floor. Whenever a request shows up, it has to grab a token to get in. No token? Sorry, come back in a second.
>
> Notice how clever that is. If traffic has been quiet for a bit, the bucket fills up to 10, so a sudden little burst of 10 real users gets served instantly—no awkward lag. But once those 10 tokens are gone, you physically cannot go faster than the steady drip of one token per second. No weird midnight-clock loopholes, smooth average speed, and just enough slack for real human behavior.
