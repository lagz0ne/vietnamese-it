---
name: vietnamese-it
description: Write or review Vietnamese that people read in a software product and its team - chat and reports, PR text, specs, app copy, public pages. Nine habits of how Vietnamese carries information, each backed by sentences that a native reader judged one by one. Use it before you write Vietnamese for tech work, and when a text reads like a translation from English.
---

# Vietnamese as people write it

A Vietnamese sentence carries information in a different way from an English one. A sentence built the English way can be correct and still be one that nobody writes. Rules taken from English writing standards ask for the English way: name the actor, use the active voice, give each English word a translated word. In the judged pairs behind this file, text written that way never won.

Where the habits come from: one product team (a recruitment platform), December 2026. A native Vietnamese product owner judged 11 batches, item by item. Some items were blind picks between candidates. Some were whole passages from a fresh agent that had only the project version of this file. In the last test, 9 of 10 new passages passed and none failed. This neutral version has the same habits; it was not tested again.

How to read the examples: ✗ lost. ✓ won. "Judge:" marks the words of the judge. "Reading:" marks a guess of the author of this file; treat it as a guess. `{product}` stands for the name of the product. The names of the product, of people and of machines were taken out of the examples. The examples keep the other words of that one product. Your product has its own words (see "Use it in your project").

## How to write

1. Know what happens in the product, and where the text stands: the line before, the heading, the page, the screen, the step in the flow. Text written from the words of a brief, and not from the event, came out obscure (Judge: "tối nghĩa"; "thiếu ngữ cảnh nên khó viết").
2. Know what the reader needs at this point. Do not state the obvious: not what a button does, not what the screen already shows. A note beside a control says the outcome of the feature in the flow. When nothing is needed, write nothing.
3. Ask how a Vietnamese person in that job writes this kind of text. Write that. Do not translate an English sentence, also not one in your head.
4. Check the nine habits.
5. Read it a second time, as the reader, one sentence at a time, and the last sentence twice: most marked sentences were the last one of a passage. Ask of each sentence:
   - Does the context, the logic or the screen already give this? Cut it. (habit 3)
   - Is one fact said with two words? Keep one. (habit 3)
   - Is there "một" where English has "a"? Is there "vẫn" for a thing that nothing changed? Cut it. (habit 3)
   - Can it be read a second way? Change the word. (habit 8)
   - Does it tell what follows an action? Mark it with "sẽ". Is it a must or a choice? Say it that strong. (habit 7)
   - Does it point at a party with "bên kia", "nó" or "chúng"? Name the party. (habit 9)
   - Is each fact still there?

## The nine habits

### 1. The thing is the topic

Start with what the sentence is about. That is usually the thing, not the person who acts.

- ✗ Tên hiện với đối tác khi quý đơn vị chọn đối tác đó.
- ✗ Quý đơn vị chọn đối tác nào thì đối tác đó mới thấy tên doanh nghiệp.
- ✓ Tên doanh nghiệp chỉ hiển thị với đối tác được chọn.
- ✓ Judge: Thông tin nhà tuyển dụng sẽ hiển thị khi tham gia.
- ✗ Một số điện thoại chỉ có một tài khoản.
- ✓ Mỗi số điện thoại chỉ đăng ký được một tài khoản.
- ✗ {product} mở lại đăng tin mới khi khoản quá hạn đã được ghi nhận thanh toán.
- ✓ Judge: Trong trường hợp quá hạn thanh toán, chức năng đăng tin mới sẽ bị tạm khóa.

### 2. No actor when the reader does not need one

Use "được" or "bị" + verb, or the verb alone ("hiển thị", "đóng"). "bị" is for a bad result, "được" for a good or neutral one. The English rule "name who does it" does not hold.

- ✗ Việc làm mới đến với bạn qua đường dẫn của đối tác tuyển dụng.
- ✗ Khi có việc làm mới, đối tác tuyển dụng sẽ gửi đường dẫn cho bạn.
- ✓ Lời mời mới sẽ được gửi qua đường dẫn của đối tác tuyển dụng.
- ✓ Đánh giá này đã bị ẩn khỏi hồ sơ uy tín của đối tác được đánh giá. (It beat "{product} đã ẩn đánh giá này khỏi ..." and "Đánh giá này đã bị {product} ẩn.": no actor, also when the system did it.)
- ✓ Đã ẩn đánh giá. Lý do đã được gửi đến {author} và {about}.
- ✗ Bạn đã rút hồ sơ của {name} khỏi tin. Vui lòng mời người khác trước ngày đánh giá.
- ✓ Hồ sơ của {name} đã được rút. Bạn có thể mời người khác thay thế trước ngày đánh giá.
- ✗ Bạn không xem được ảnh khuôn mặt và số căn cước đầy đủ của ứng viên.
- ✓ Để bảo vệ ứng viên, ảnh khuôn mặt và số căn cước đầy đủ không được hiển thị. (No "bạn", and the purpose comes first.)

Name the actor when the actor is the news. Then stop: the name is enough.

- ✓ An Phát sẽ báo cho bạn khi có thông tin mới về việc làm.
- ✗ Đối tác tự gửi đường dẫn qua kênh đã chọn. (Judge: nobody says "tự gửi". The judge read it as "sent automatically", the opposite of the fact.)
- ✗ Đối tác gửi đường dẫn cho ứng viên qua kênh đã chọn. {product} không gửi. (Judge: "Đối tác gửi" already says that the product does not; the two exclude each other.)
- ✓ Đối tác gửi đường dẫn cho ứng viên qua kênh đã chọn.

So: no "tự" + verb to say who does it, and no second clause that denies the other actor.

### 3. Say only what the reader cannot get alone

Drop the subject that the line before gave, "bạn" where the page already speaks to the person, a noun said twice, a condition said twice.

- ✗ Bạn chưa có lời mời nào. ✓ Chưa có lời mời nào.
- ✗ Trang bạn mở không có, hoặc tài khoản của bạn không xem được trang này.
- ✓ Trang này không tồn tại hoặc tài khoản của bạn không có quyền xem.
- ✗ Phí thuê bao được tính theo tháng, cho mỗi vai trò mà tổ chức đã đăng ký. (Judge: can be merged; Vietnamese says it shorter.)
- ✓ Phí thuê bao được tính hằng tháng cho mỗi vai trò đã đăng ký.

Drop what the logic gives, and what the screen gives:

- ✗ Hồ sơ đã gửi sẽ được {product} chuẩn hóa ... (Judge: "phải gửi rồi thì mới chuẩn hoá được chứ". A profile is standardised only after it is sent.)
- ✓ Hồ sơ sẽ được {product} chuẩn hóa trước khi gửi đến doanh nghiệp.
- ✗ Bạn không xem được ảnh khuôn mặt, số căn cước đầy đủ hay mã PIN của ứng viên. (Judge: why could anyone know the PIN? Reading: a PIN is secret by its nature, so "you cannot see the PIN" says the obvious and makes the reader doubt.)

Say a thing once. Two words for one fact is one word too many:

- ✗ Đánh giá này đã bị ẩn, không còn hiển thị trên hồ sơ uy tín của đối tác được đánh giá. (Judge: "ẩn" and "không còn hiển thị" describe the same thing twice.)
- ✓ Đánh giá này đã bị ẩn khỏi hồ sơ uy tín của đối tác được đánh giá.

Do not say what did not change. And no "một" for the English "a":

- ✗ Đánh giá vẫn được công bố. {reporter} nhận lý do và vẫn có thể gửi một phản hồi. (A note under the choice "Giữ nguyên". Judge: "một" is implied, like "a" and "one": nobody says it. And "vẫn" tells a continuation that is implied: nothing was done to change the thing, so of course it goes on. It describes the obvious.)
- ✓ Lý do sẽ được gửi đến {reporter}. {reporter} có thể gửi phản hồi cho đánh giá. (The first sentence is gone too: under "Giữ nguyên", the reader knows that the review stays.)
- "một" stays when the number is the news: ✓ Bạn chỉ có thể gửi một phản hồi.
- "vẫn" stays when a change makes the reader expect the opposite: ✓ Đánh giá bị ẩn sẽ không được tính vào điểm trung bình, nhưng vẫn được lưu trong lịch sử. ✓ Judge: Các tin tuyển dụng đang mở sẽ vẫn tiếp tục được hiển thị. (after "chức năng đăng tin mới sẽ bị tạm khóa")

Say the state. Let the reader take the result from it. Add the result only when the state alone does not answer the question of the reader.

- ✗ Hồ sơ chưa gửi lần này vẫn gửi được đến hết hạn 20/12/2026. (Judge: "tối nghĩa")
- ✓ Hạn gửi hồ sơ: hết ngày 20/12/2026.
- ✗ Tin tuyển dụng đã ngừng nhận người nên không tạo thêm được đường dẫn. (Judge: nobody says "ngừng nhận người"; describe the state and leave the rest implied.)
- ✓ Tin tuyển dụng đã đóng, không thể tạo thêm đường dẫn. (It beat "Tin tuyển dụng đã đóng." alone. Here the reader asks why the button is gone, so the result stays.)

Short is not the goal. A version that lost a fact, or became hard to understand, also lost:

- ✗ Việc cần làm liên quan đến đề xuất đó cũng được đóng. (It no longer says whose.)
- ✓ Khi đó, việc đang chờ Quản trị viên và đối tác đăng tin xử lý cũng đóng theo.
- ✗ Anh thợ hàn nộp giấy tờ cho đơn vị cung ứng, rồi chờ gọi.
- ✓ Một thợ hàn nộp hồ sơ cho đơn vị cung ứng lao động và chờ được gọi đi làm.

### 4. The usual word, with an exact meaning

Write the word, and the group of words, that people in the field write. Not a part-by-part translation. Not a short project word where the full word is the usual one. Not a loose word where an exact one exists.

- ✗ cập nhật đến bạn thông tin việc làm ✓ báo cho bạn khi có thông tin mới về việc làm
- ✗ đưa giấy tờ, chờ điện thoại ✓ nộp hồ sơ, chờ được gọi đi làm
- ✗ hiện ✓ hiển thị
- ✗ Trang bạn mở không có ✓ Trang này không tồn tại; không có quyền xem
- ✗ ngừng nhận người ✓ Tin tuyển dụng đã đóng: the state has a usual name
- ✗ trang không cho biết số điện thoại hay mã PIN bị sai (Judge: not "không cho biết" but "không làm lộ". The word carries the purpose: it is about a leak.)
- ✓ Trang không làm lộ phần nào sai, theo khuyến nghị của OWASP về thông báo lỗi khi đăng nhập.
- ✗ Ứng viên có thể rút lại sự đồng ý trước khi tin đóng.
- ✓ Ứng viên được rút lại đồng ý bất cứ lúc nào trước khi tin tuyển dụng đóng. ("được" for a right, no "sự", the full name of the thing)
- ✓ Judge, on a formal page: chức năng đăng tin mới; các tin tuyển dụng đang mở; trong trường hợp quá hạn thanh toán

### 5. Developer words as developers say them

In text for developers (chat, bug reports, PR text, specs, handoff notes), keep the English word that Vietnamese developers say. Do not make a Vietnamese word for it.

- ✗ 6 điểm gãy ✓ 6 breakpoint
- ✗ Mã khởi động giảm ... ✓ Bundle tải lúc mở trang giảm ...
- ✗ việc mở, việc đang chờ, đầu việc ✓ Mỗi task thuộc về một tài khoản, không thuộc về người dùng cụ thể.
- ✗ 982 kiểm thử đạt ✓ 982 test pass
- ✗ bản chép; báo lệch; không làm hỏng lần kiểm tra ✓ bản copy; báo drift; không làm check fail
- ✗ tệp, gộp, ở gốc, luật, Lint chỉ kiểm ✓ file, merge, root của repo, lint rule, lint chỉ check (a handoff note)
- ✗ Sửa lỗi B.4 hỏng trang với tin đối tác không mở được (...; có kiểm thử).
- ✓ Fix lỗi trang B.4 bị crash khi đối tác mở tin không có quyền mở. Khi đó, mọi /tin/$post đều hiển thị trang không tìm thấy. Đã có test.
- ✓ In chat reports that passed: empty state, string, key, type, view, diff, commit, check, test, fix.

A word that has a settled Vietnamese name keeps it, also in a spec:

- ✗ Do server chỉ lưu hash của đường dẫn nên ... ✓ Do máy chủ chỉ lưu mã băm của đường dẫn nên đường dẫn chỉ hiển thị một lần.

But a spec says what the product does, not how it works inside. The actor is "hệ thống" or the name of the product:

- ✗ Do máy chủ thay tên bằng dòng chữ này trước khi gửi trang nên ... (Judge: not "máy chủ"; use "hệ thống" or the product; do not describe how it runs.)
- ✓ Do hệ thống thay tên bằng dòng chữ này trước khi gửi trang nên tên của đối tác đăng tin không có trong dữ liệu của trang.

For the item a person gets in an app, "tác vụ" and "task" both passed. In app copy, "file" and "tệp" both passed. There, keep the words that the product already has.

How much English depends on the kind of text. Judge, on the fix line above: right, but rather casual; it is the voice of a bug report, where the mix of English and Vietnamese can be even stronger.

### 6. Link the sentences, one relation in each

Vietnamese joins linked events with small words: "thì", "khi đó", "cũng ... theo", "đều", "vẫn". Do not cut them into a row of short sentences.

- ✗ Một lần, anh đến nơi nhận việc. Vị trí đã đủ người.
- ✓ Có lần anh đến nơi nhận việc thì vị trí đã đủ người.
- ✓ Khi đó, việc đang chờ ... cũng đóng theo.
- ✓ sim:check, build, check:speed đều pass.

Cause and result in running text: the pair "do ... nên ...".

- ✗ Không đổi code của app nên không chạy test. (Judge: cause and result)
- ✓ Do không đổi code của app nên không chạy test. (It beat "Không chạy test, vì ..." and "PR này không đổi code của app nên không cần chạy test.")
- ✓ ... `tsc` báo 2 lỗi trong `src/routes/partner-views.tsx`, đều do type `Catalog` chưa có key `tooBig`.

In a short app note, the state and its result stand side by side with a comma, with no "do ... nên": ✓ Tin tuyển dụng đã đóng, không thể tạo thêm đường dẫn.

One sentence carries one relation. Do not hang a reason inside a list inside a result. Give the reason its own sentence.

- ✗ Do doanh nghiệp phản hồi chậm nên đơn vị không biết người nào được chọn, người nào bị loại vì đơn vị khác đã gửi hồ sơ của người đó trước, và người nào sẽ thực sự đi làm vào ngày đầu tiên. (Judge: the last part is too complex.)
- ✓ Do doanh nghiệp phản hồi chậm nên đơn vị không biết ai được chọn, ai bị loại và ai sẽ thực sự đi làm. Có người bị loại chỉ vì một đơn vị khác đã gửi hồ sơ của họ trước.

A condition of a rule gets its own sentence, not brackets:

- ✗ ... hoặc "Lý do khác" (cần ghi rõ lý do). ✓ Với "Lý do khác", đối tác phải ghi rõ lý do.

"rồi" for the next step lost in a spec and passed in chat. Reading: it is a word of speech and of stories.

- ✗ Người đăng ký nhập họ tên, chức danh, ... và email công việc, rồi đồng ý với điều khoản sử dụng. (a spec; Judge: "Chữ rồi không phù hợp")
- ✓ Bạn cần làm: xem diff, rồi trả lời "commit". (chat)

### 7. Mark the time and the force

A Vietnamese verb does not change form. A small word before it tells when, and how strong: "sẽ" (after), "phải" (must), "có thể" (may), "được" (has the right).

Time. The order of events needs a mark. When a sentence tells what follows an action or an event, mark it with "sẽ". A standing rule or a state has no "sẽ".

- ✗ Nút "Trả lại để bổ sung" trả hồ sơ về cho đối tác ... Đối tác cũng nhận được task "Hoàn tất thông tin đối tác". (Judge: the last sentence tells an action that follows the action before, so it needs "sẽ".)
- ✓ Đối tác cũng sẽ nhận được tác vụ "Hoàn tất thông tin đối tác".
- ✗ Tài khoản của người đăng ký là tài khoản chính của đối tác vừa được tạo. (Judge: write it as what will be true after.)
- ✓ Người đăng ký cũng sẽ là tài khoản chính của đối tác vừa được tạo.
- ✓ Lời mời mới sẽ được gửi qua đường dẫn của đối tác tuyển dụng.
- ✓ Hồ sơ sẽ được {product} chuẩn hóa trước khi gửi đến doanh nghiệp.

No "sẽ" for a rule, a state, or a condition with its rule:

- ✓ Mỗi số điện thoại chỉ đăng ký được một tài khoản.
- ✓ Tên doanh nghiệp chỉ hiển thị với đối tác được chọn.
- ✓ Khi mã PIN đúng, lời mời mới được thêm vào chính tài khoản đó.

Force. Say a must as a must, and a choice as a choice.

- ✗ Đường dẫn chỉ mở được bằng số điện thoại này. (a hint under the field "Số điện thoại". Judge: it is a must, so it has to be more decisive.)
- ✓ Ứng viên sẽ phải nhập đúng số điện thoại này để mở đường dẫn. (Judge: "sẽ phải", because the must is about a time that has not come yet.)
- ✗ Chưa có đường dẫn nào. Mỗi ứng viên cần một đường dẫn riêng.
- ✓ Chưa có đường dẫn nào. Vui lòng tạo một đường dẫn riêng cho mỗi ứng viên. (Reading: what the reader has to do is said as a request to the reader, not as a general fact with "cần".)
- ✓ Khi rút, đối tác phải chọn một trong ba lý do: ...
- ✓ Bạn có thể mời người khác thay thế trước ngày đánh giá. (It beat "Vui lòng mời người khác ...". Reading: to invite another person is a choice, so "có thể" and not an order.)

### 8. One reading only

Vietnamese words do not change form, and the small words carry several meanings: "được" (is done to; may; manages to), "tự" (by oneself; automatically), "mới" (new; just now), "đến" (to; until). Read each sentence for a second meaning. If there is one, change the word.

- ✗ Đối tác tự gửi đường dẫn ... (The judge read it as "sent automatically", the opposite of the fact.)
- ✗ Hồ sơ chưa gửi lần này vẫn gửi được đến hết hạn 20/12/2026. (Judge: "tối nghĩa")
- ✗ tài khoản chính của đối tác mới (Judge: "mới" is not clear.) ✓ đối tác vừa được tạo
- ✗ {reporter} sẽ nhận được lý do và vẫn được gửi một phản hồi cho đánh giá. (Reading: beside "nhận được", "vẫn được gửi" reads as "is still sent".)

"được" + verb for a right won where it has one reading: ✓ Ứng viên được rút lại đồng ý bất cứ lúc nào ... ✓ Đối tác chỉ được gửi tin tuyển dụng ... khi tài khoản đã được xác minh.

### 9. Name the party, do not point at it

Where English says "it", "they" or "the other side", Vietnamese says the name or the role again.

- ✗ Đánh giá của mỗi bên chỉ hiển thị với bên kia khi cả hai bên đều đã gửi. (Judge: "bên này", "bên kia" are not used when there are only two parties; use the name directly before any other way to refer to the party.)
- ✓ Đánh giá chỉ được hiển thị khi bạn và đối tác đều đã gửi. (It beat "Bạn và đối tác chỉ xem được đánh giá của nhau khi cả hai đã gửi." and "Hai bên chỉ thấy đánh giá của nhau khi cả hai đã gửi.")
- ✗ ... không còn trong hồ sơ uy tín của bên kia. ✓ ... khỏi hồ sơ uy tín của đối tác được đánh giá.
- ✓ ... tên của đối tác đăng tin, nơi làm việc theo đúng nội dung đối tác đăng tin đã ghi, người liên hệ là tài khoản chính của đối tác đăng tin ... (The role is said three times in one sentence, and the paragraph passed.)

## By kind of text

### Chat with the user

"tôi" and "bạn". Compact. Developer words. ✓ Tôi đã fix lỗi đăng nhập, test đăng nhập đã pass. Bạn nên chạy `bun run check` trước khi merge.

A report that passed:

> Tôi đã viết lại empty state của trang chủ người lao động, chỉ sửa một string trong `src/copy/vi.ts`.
>
> - Đã làm: sửa câu empty state trong `src/copy/vi.ts`. Chưa commit.
> - Kết quả: `bun run check:style` 0 lỗi, `tsc` không có lỗi. Chưa chạy `bun run check` (982 test) vì máy này không được chạy check nặng; cần chạy trên cloud.
> - Bạn cần làm: xem diff, rồi trả lời "commit".

A report of blocked work that passed:

> Tôi chưa so sánh được trang "Đánh giá chéo" với design trên canvas.
>
> - Đã làm: đọc `spec/SPEC-cross-review.md` và `src/copy/review.ts`. Không sửa file nào.
> - Bị chặn: MCP server của canvas yêu cầu đăng nhập, nhưng tôi không đăng nhập được.
> - Bạn cần làm: chạy `/mcp`, đăng nhập, rồi trả lời "tiếp".

A question with two options that won. Each option starts with the word of the answer. It beat numbered options and one prose paragraph.

> Skill cũ: giữ hay xóa?
>
> - Giữ: dùng cả hai skill đến khi skill mới pass thêm vài batch eval.
> - Xóa: xóa ngay, tài liệu của repo trỏ sang skill mới.
>
> Tôi đề xuất giữ, vì skill mới vẫn là bản nháp.

### PR text

✓ `bun run check`: 982 test pass; sim:check, build, check:speed đều pass. A short PR text that passed:

> Sửa 6 string của app theo wording đã được duyệt
>
> ## Thay đổi
>
> - Sửa 4 string trong `src/copy/review.ts` và 2 string trong `src/copy/own-posts.ts`, theo wording đã được duyệt.
> - Không đổi logic.
>
> ## Kiểm tra
>
> - `bun run check:style`: 0 lỗi.
> - `tsc`: không có lỗi.
> - Do máy dev không được chạy check nặng nên chưa chạy `bun run check`. CI phải chạy check này trước khi merge.

### Specs and requirements

Full terms, "được" for what a role may do, no "rồi", settled Vietnamese names such as máy chủ and mã băm, "sẽ" for what follows an action (habit 7). Spec paragraphs that passed whole:

> Nếu số căn cước đã có tài khoản thì màn hình B.U1 chỉ yêu cầu nhập mã PIN và bỏ qua bước xác minh danh tính. Khi mã PIN đúng, lời mời mới được thêm vào chính tài khoản đó. Nếu số điện thoại đã được người khác đăng ký thì trang báo lỗi ngay tại trường số điện thoại.

> Sau khi gửi, trang "Tài khoản" của đối tác sẽ hiển thị trạng thái "Chờ xác minh" và dòng "{product} đang xem thông tin đối tác". Quản trị viên cũng sẽ nhận được tác vụ "Xác minh đối tác".

> Đối tác chưa được chọn có thể rút đăng ký. Khi rút, đối tác phải chọn một trong ba lý do: "Không đủ người phù hợp", "Lịch không phù hợp" hoặc "Lý do khác". Với "Lý do khác", đối tác phải ghi rõ lý do. Khi đó, việc đang chờ Quản trị viên và đối tác đăng tin xử lý cho đăng ký này cũng sẽ đóng theo.

> Đối tác sẽ thấy dòng "{product} trả lại đề xuất của bạn" cùng lý do. Đối tác sửa hồ sơ thầu và bấm "Gửi lại đề xuất". Khi đó, đề xuất sẽ quay lại hàng chờ kiểm tra của Quản trị viên.

A problem story of a requirement that passed:

> (Câu chuyện giả định, sẽ được thay bằng câu chuyện thực tế.) Một doanh nghiệp cần tuyển 40 thợ hàn trong ba tuần. Bộ phận tuyển dụng gửi yêu cầu đến nhiều đơn vị cung ứng lao động qua điện thoại và tin nhắn. Mỗi đơn vị hiểu yêu cầu theo một cách và gửi hồ sơ theo mẫu riêng. Có người được hai đơn vị cùng gửi hồ sơ. Vì vậy, bộ phận tuyển dụng không biết hiện đã có bao nhiêu người, ai sẽ đến làm và ai đã rút.

### Handoff notes and developer docs

Developer words stay English (habit 5). One sentence opens the list and says what the list is. A reason joins its fact with "Vì vậy," or "nhưng". This note beat a version with Vietnamese words made for the English ones:

> Tính đến ngày 10/12/2026, các điều kiện sau đang chặn bước merge ds vào production.
>
> - P1. Build production chưa có Tailwind: `vite.config.ts` ở root của repo chưa có plugin Tailwind. Chưa có file nào trong `src/` dùng `#ds`. Vì vậy, ds chưa chạy được trong app.
> - P2. Ba file của ds dùng `useState`: `multi-pick.tsx`, `file-field.tsx`, `month-calendar.tsx`. App không dùng `useState` (lint rule `react-state`), nhưng lint chỉ check `src/**`.

### App copy

A note says the outcome, not what a button does. Product words and names stay as the product has them. Buttons: verb + object (✓ Xác minh đối tác; Trả lại để bổ sung).

Notes that passed or won:

- ✓ Empty list: Chưa có lời mời nào. Lời mời mới sẽ được gửi qua đường dẫn của đối tác tuyển dụng.
- ✓ Empty card above the button "Tạo đường dẫn": Chưa có đường dẫn nào. Vui lòng tạo một đường dẫn riêng cho mỗi ứng viên.
- ✓ Before leaving a page: Các đường dẫn chỉ hiển thị trên trang này. Vui lòng tải file Excel về trước khi rời trang.
- ✓ Under a new link: Đường dẫn này chỉ hiển thị một lần. Vui lòng sao chép và gửi đường dẫn cho người lao động.
- ✓ Under a field: Ứng viên sẽ phải nhập đúng số điện thoại này để mở đường dẫn.
- ✓ Under a text box: Bạn chỉ có thể gửi một phản hồi. Phản hồi sẽ hiển thị cùng đánh giá trên hồ sơ uy tín của bạn.
- ✓ An error under a field: File vượt quá 10 MB. Vui lòng chọn file nhỏ hơn. (✗ File chưa được tải lên vì vượt quá 10 MB. Vui lòng chọn file PDF, JPG hoặc PNG có dung lượng tối đa 10 MB.)
- ✓ An error with a way out: Không chụp được ảnh màn hình. Bạn có thể dán ảnh bằng Ctrl+V hoặc chọn tệp ảnh.
- ✓ After an action: Đã ẩn đánh giá. Lý do đã được gửi đến {author} và {about}.
- ✓ After an action: Đã ghi nhận phản hồi. Báo lỗi {code} đã quay lại trạng thái "Chờ xử lý".
- ✓ After an action, with the next step: Hồ sơ của {name} đã được rút. Bạn có thể mời người khác thay thế trước ngày đánh giá.
- ✓ Before a decision: Vui lòng ghi rõ lý do cho quyết định. Đánh giá bị ẩn sẽ không được tính vào điểm trung bình, nhưng vẫn được lưu trong lịch sử.
- ✓ In a confirm dialog: Sau khi xác nhận, tin sẽ đóng và ghi nhận {n} người đã nhận việc. Các lời mời nhận việc chưa có phản hồi sẽ hết hiệu lực. Phần đánh giá chéo với các đối tác sẽ mở trong 14 ngày. (✗ "Tin sẽ được đóng ...", "... sẽ bị hủy", "bạn sẽ có 14 ngày để đánh giá các đối tác")
- ✓ Privacy note: Để bảo vệ ứng viên, ảnh khuôn mặt và số căn cước đầy đủ không được hiển thị.
- ✓ Under a result: Kết quả đã được ghi vào hồ sơ của bạn và gửi đến {employer}.
- ✓ A page that is not there: Trang này không tồn tại hoặc tài khoản của bạn không có quyền xem.

App notes are the weak kind: of 18 whole notes from a fresh agent, 6 passed. What was marked: a word that the screen or the logic already gives, a thing said twice, a loose word, a word with two readings, a weak word for a must, "bên kia" for a party that has a name. Write an app note last, and do the second read of step 5 on each sentence.

### Public pages

Formal and complete, with the formal form of address of the product (here "quý đơn vị"). Answers that passed whole:

> {product} tính hai loại phí: phí thuê bao và phí nền tảng. Phí thuê bao được tính hằng tháng cho mỗi vai trò đã đăng ký. Phí nền tảng được tính theo số người ghi trên mỗi tin tuyển dụng. Mức phí áp dụng theo biểu phí hiện hành. Để biết thêm chi tiết, quý đơn vị vui lòng đặt lịch tại trang "Đặt lịch trao đổi".

> Quý đơn vị tạo một đường dẫn riêng cho mỗi người lao động. Sau đó, người lao động sẽ mở đường dẫn, xác minh danh tính và đồng ý chia sẻ hồ sơ. (The judge would write "sẽ tiến hành mở đường dẫn" in place of "sẽ mở đường dẫn".)

## Not judged yet

Do not treat these as habits.

- How casual PR text can be.
- "link" or "đường dẫn" in app copy. "copy" or "sao chép" in a spec.
- Commit subjects. The judge said they are not important.
- Text for other fields than software and recruitment.

## Use it in your project

- The words of the product win over this file: its glossary, its role names, its form of address ("bạn", "quý khách", "quý đơn vị"), the copy it already has.
- One judge formed these habits. Another team can judge another way. When a native reader of your team marks a text that was written with this file, keep the text and the words of the reader, and change the habit in your copy.
- To add a habit: write candidates that differ in one choice. Show them to a native reader with no mark of which is which. Record the pick and the reason. Then write the habit with those sentences. Give each item enough context to write from: a lone sentence from the middle of a spec is a bad item.
- To test the whole file: give a fresh agent only this file and briefs of facts in English. Let the native reader rate each passage: pass, small fix, or fail. The bar that the project version met: of 10 new passages, 8 or more pass and none fails.
- Do not add a habit that no judged sentence backs. Put it under "Not judged yet".
