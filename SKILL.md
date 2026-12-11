---
name: vietnamese-it
description: Write or review Vietnamese that people read in a software product and its team - chat and reports, PR text, specs, app copy, public pages. Nine habits of how Vietnamese carries information, each backed by sentences that a native reader judged one by one. Use it before you write Vietnamese for tech work, and when a text reads like a translation from English.
---

# Vietnamese as people write it

A Vietnamese sentence carries information in a different way from an English one. A sentence built the English way can be correct and still be one that nobody writes. Rules taken from English writing standards ask for the English way: name the actor, use the active voice, give each English word a translated word. In the judged pairs behind this file, text written that way never won.

Where the habits come from: one product team (a recruitment platform), December 2026. A native Vietnamese product owner judged 13 batches, item by item. Some items were blind picks between candidates. Some were whole passages from a fresh agent that had only the project version of this file. In the test of the nine habits, 9 of 10 new passages passed and none failed.

Then the file was used. An agent with this neutral version reviewed the app copy of a second product and made 186 fixes. Another agent fixed 49 names of UI parts in the first product. The judge saw 14 of those fixes blind, old text against new: the new text won 10, the old text won 0, both passed 1, and no text passed 3. The fixes made the text 13% to 25% longer; longer was not what lost. Those verdicts are in this file now. In the test after that, a fresh agent with the project version wrote 10 short app texts and all 10 passed; it reviewed 20 old texts, changed none of the 10 good ones, and the judge passed 9 of its 10 fixes of the bad ones. This neutral version has the same habits; as a whole file it was not tested again.

How to read the examples: ✗ lost. ✓ won. "Judge:" marks the words of the judge. "Reading:" marks a guess of the author of this file; treat it as a guess. `{product}` stands for the name of the product. The names of the product, of people and of machines were taken out of the examples. The examples keep the other words of that one product. Your product has its own words (see "Use it in your project").

## How to write

1. Know what happens in the product, and where the text stands: the line before, the heading, the page, the screen, the step in the flow. Text written from the words of a brief, and not from the event, came out obscure (Judge: "tối nghĩa"; "thiếu ngữ cảnh nên khó viết").
   Then read the word list of the project for this kind of text (see "Use it in your project"). One thing has one word, and that word comes from the list, not from you (Judge: a word for a thing needs consistency, so it comes from a glossary). In the review of the second product, five fixes used the usual word where the project had its own word, and the tests of the project refused them.
2. Know what the reader needs at this point. Do not state the obvious: not what a button does, not what the screen already shows. A note beside a control says the outcome of the feature in the flow. When nothing is needed, write nothing.
3. Ask how a Vietnamese person in that job writes this kind of text. Write that. Do not translate an English sentence, also not one in your head. An English brief or source string can be badly worded too (Judge, on three source strings: "english one is also actually very bad"; a little rude; a short English phrase does not carry its context). Take the fact from it, not the shape.
4. Check the nine habits.
5. Read it a second time, as the reader, one sentence at a time, and the last sentence twice: most marked sentences were the last one of a passage. Ask of each sentence:
   - Does the context, the logic or the screen already give this? Cut it. (habit 3)
   - Is one fact said with two words? Keep one. (habit 3)
   - Is there "một" where English has "a"? Is there "vẫn" for a thing that nothing changed? Cut it. (habit 3)
   - Can it be read a second way? Change the word. (habit 8)
   - Does it tell what follows an action? Mark it with "sẽ". Is it a must or a choice? Say it that strong. (habit 7)
   - Does it point at a party or a thing with "bên kia", "nó" or "chúng"? Name it, or leave the object out. (habit 9)
   - Is a short word standing where the full word is the usual one ("hiện", "kiểm", "hộp")? Write the full word. (habit 4)
   - Does a thing "nói" something, or does a verb stand as the subject? That is the English shape. (habits 1 and 4)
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
- ✗ Đóng vẫn giữ góp ý. ✓ Góp ý sẽ được giữ lại khi đóng. (A hint beside the button "Đóng". A bare verb as the subject is the English "Closing keeps ...". The thing is the topic, and the action becomes "khi đóng".)

A label with a count is the other way round: the state comes first. When the thing comes first, the verb needs "được".

- ✓ Đã chọn 3 tệp ✗ 3 tệp đã chọn (Judge: the second lacks "được": "3 tệp đã được chọn".)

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
- "vẫn" stays when it is the news: ✓ Tải lại trang để tiếp tục. Nếu vẫn lỗi, vui lòng gửi mã lỗi cho chúng tôi. (The error is still there after the reload. It beat "Nếu lỗi còn, gửi mã lỗi cho chúng tôi.")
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
- ✗ Kết quả hiện khi lần gọi xong. ✗ Kết quả sẽ hiện khi lần gọi xong. ✓ Kết quả sẽ hiển thị khi lần gọi kết thúc. ("sẽ" alone was not enough; the full words won.)
- ✗ Chưa kiểm ✓ Chưa kiểm tra (a status chip: the full word won also where space is small)
- ✗ Hộp tin đã thay đổi ✓ Hộp thoại tin đã thay đổi (the name of a UI part)
- ✗ Bạn không xem được dự án này ✓ Bạn không có quyền xem dự án này (the title of an error page: an access error names the right, "không có quyền" + verb)
- ✗ Không có gì khớp ✓ Không có kết quả phù hợp (a filter that finds nothing: the phrase that apps use won over plain speech)

A thing does not "nói". That is the English "the card says".

- ✗ Thẻ bị từ chối nói lý do và cách sửa, và không còn nút Tạo. ✗ Thẻ bị từ chối cho biết lý do và cách sửa, và không còn nút Tạo. (None picked. Judge: not "say", it should be "state"; and "has no button" should tell that the button will be hidden.) The judge gave no Vietnamese wording. Reading: "nêu lý do".
- ✓ Nút "Gửi lại đề xuất" sẽ hiển thị sau khi hồ sơ thầu được sửa. (A later note of the same kind that passed: the button is the topic, and the sentence tells when it will show.)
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
- ✗ Không có kết nối. Kiểm tra mạng. ✗ Không có kết nối. Hãy kiểm tra mạng. ✓ Không có kết nối. Vui lòng kiểm tra mạng. (A request in an error is "Vui lòng", not the bare verb and not "Hãy". In the review of the second product, agents with this file wrote "Vui lòng" in 13 errors and "Hãy" in 9.)
- ✓ Khi rút, đối tác phải chọn một trong ba lý do: ...
- ✓ Bạn có thể mời người khác thay thế trước ngày đánh giá. (It beat "Vui lòng mời người khác ...". Reading: to invite another person is a choice, so "có thể" and not an order.)

A short label that tells a result did not pass with "sẽ" and did not pass without it:

- ✗ Chỉ bạn thấy ✗ Chỉ bạn sẽ thấy (A note under the place where a file is dropped; no pick. Judge: a short paraphrase of the English does not fit, because the context is not clear. Vietnamese usually says "đây là <something> riêng của bạn", or something else that implies the result.)
- ✓ Ghi chú này chỉ hiển thị với các tài khoản thuộc đối tác của bạn. (A later note of the same kind that passed: the thing is named, and who sees it is a state.)

### 8. One reading only

Vietnamese words do not change form, and the small words carry several meanings: "được" (is done to; may; manages to), "tự" (by oneself; automatically), "mới" (new; just now), "đến" (to; until). Read each sentence for a second meaning. If there is one, change the word.

- ✗ Đối tác tự gửi đường dẫn ... (The judge read it as "sent automatically", the opposite of the fact.)
- ✗ Hồ sơ chưa gửi lần này vẫn gửi được đến hết hạn 20/12/2026. (Judge: "tối nghĩa")
- ✗ tài khoản chính của đối tác mới (Judge: "mới" is not clear.) ✓ đối tác vừa được tạo
- ✗ {reporter} sẽ nhận được lý do và vẫn được gửi một phản hồi cho đánh giá. (Reading: beside "nhận được", "vẫn được gửi" reads as "is still sent".)

A word for time can name a point or a span. "giờ" is the clock time and also a window of one hour:

- ✗ Bạn đã gửi quá nhiều báo cáo trong giờ này. Vui lòng gửi lại sau {time}. (Judge: the sentence describes a time window. The two units differ a little, and one word cannot serve both, because that confuses. It is like percentage and percentage point.) Reading: name the window with its own word, as in "trong 1 giờ qua" or "khung giờ này", and keep "giờ" for the clock time.

"được" + verb for a right won where it has one reading: ✓ Ứng viên được rút lại đồng ý bất cứ lúc nào ... ✓ Đối tác chỉ được gửi tin tuyển dụng ... khi tài khoản đã được xác minh.

### 9. Name the party, do not point at it

Where English says "it", "they" or "the other side", Vietnamese says the name or the role again.

- ✗ Đánh giá của mỗi bên chỉ hiển thị với bên kia khi cả hai bên đều đã gửi. (Judge: "bên này", "bên kia" are not used when there are only two parties; use the name directly before any other way to refer to the party.)
- ✓ Đánh giá chỉ được hiển thị khi bạn và đối tác đều đã gửi. (It beat "Bạn và đối tác chỉ xem được đánh giá của nhau khi cả hai đã gửi." and "Hai bên chỉ thấy đánh giá của nhau khi cả hai đã gửi.")
- ✗ ... không còn trong hồ sơ uy tín của bên kia. ✓ ... khỏi hồ sơ uy tín của đối tác được đánh giá.
- ✓ ... tên của đối tác đăng tin, nơi làm việc theo đúng nội dung đối tác đăng tin đã ghi, người liên hệ là tài khoản chính của đối tác đăng tin ... (The role is said three times in one sentence, and the paragraph passed.)

The same for a thing. "nó" and "chúng" for a thing that has a name lost:

- ✗ Không có @anh-bia. Sửa hoặc gỡ nó rồi gửi lại. ✗ Không có @anh-bia. Vui lòng sửa hoặc gỡ nó rồi gửi lại.
- ✓ Không có @anh-bia. Vui lòng sửa hoặc gỡ @anh-bia rồi gửi lại. (Judge: the second name can also be left out, because the sentence already implies it. So: the name again, or no object. Not "nó".)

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

Short app texts that won against the text they replaced, or that passed whole from a fresh agent:

- ✓ Status chip: Chưa kiểm tra. Chưa đối chiếu.
- ✓ Toolbar, after a pick: Đã chọn 3 tệp
- ✓ Title of an error page: Bạn không có quyền xem dự án này
- ✓ Error line: Không có kết nối. Vui lòng kiểm tra mạng.
- ✓ A filter finds nothing: Không có kết quả phù hợp. Không có tin phù hợp với bộ lọc đã chọn.
- ✓ Hint beside "Hủy": Nội dung đã nhập sẽ được lưu thành bản nháp khi đóng.
- ✓ Error under a file field: Dòng 7 chưa có số điện thoại, chưa có đường dẫn nào được tạo. Vui lòng sửa hoặc xóa dòng 7 rồi tải file lên lại.
- ✓ Body of the dialog "Xóa tài khoản phụ {name}?": Sau khi xác nhận, {name} sẽ không thể đăng nhập nữa. Các tác vụ {name} đang xử lý sẽ được chuyển cho tài khoản chính. Tin và hồ sơ của đối tác không bị ảnh hưởng.
- ✓ After "Gửi bảng kê": Đã gửi bảng kê đến đối tác đăng tin. Kết quả đối chiếu sẽ hiển thị trên trang "Bảng kê".

Before those verdicts were in the file, app notes were the weak kind: of 18 whole notes from a fresh agent, 6 passed. What was marked: a word that the screen or the logic already gives, a thing said twice, a loose word, a word with two readings, a weak word for a must, "bên kia" for a party that has a name. Write an app note last, and do the second read of step 5 on each sentence. After the verdicts above were added, 10 of 10 short app texts passed.

### Names of UI parts

A list of the parts of a design system, read by designers and developers. The words for the kinds of part come from the word list of the project.

- ✓ Hộp thoại tin đã thay đổi ✗ Hộp tin đã thay đổi
- Both passed: Thẻ đăng ký của bạn; Thẻ "Đăng ký của bạn" (Judge: it depends on the context. In a requirement either works; UI copy may differ.)
- No pick: "Tab của tin" or "Thẻ chuyển phần của tin" (Judge: this needs consistency, so the word comes from the glossary. The judge then chose "Tab" for that project.)

### When you review old text

From use, not judged, but for the first line:

- A fix of a kind that the judge picked is a gain, also when it makes the text longer.
- Read the word list and the glossary of the project before the first fix. A fix that breaks the word of the project is not a fix.
- The same English, or the same thing, gets the same Vietnamese in every string. Look at the strings beside it before you change one. In the second product, two agents gave two names to one menu.
- Search the tests for the old text before you change it.
- A fix that is only taste (no wrong reading, no English shape, no listed word) is not judged yet as worth its cost: 86 such fixes changed 41 test files.

Nine fixes from a fresh agent that the judge passed (texts of the second product):

- ✗ Bạn không mở được lượt chạy của dự án này. ✓ Bạn không có quyền mở lượt chạy của dự án này.
- ✗ Đã bắt đầu kiểm; kết quả hiện trên thẻ của tệp trong Thư viện ✓ Đã bắt đầu kiểm tra. Kết quả sẽ hiển thị trên thẻ của tệp trong Thư viện.
- ✗ 2 ảnh đã chọn ✓ Đã chọn 2 ảnh
- ✗ Chưa gửi: lượt chạy này đang bận. Hãy gửi lại khi nó xong. ✓ Chưa gửi được. Trợ lý đang trả lời trong lượt chạy này. Vui lòng gửi lại khi trợ lý trả lời xong.
- ✗ Thẻ công cụ bị lỗi nói lý do trong ghi chú (i). ✓ Thẻ công cụ bị lỗi sẽ hiển thị lý do trong ghi chú (i).
- ✗ Video này dài hơn 20 phút. Hãy mang video ngắn hơn. ✓ Video này dài hơn 20 phút. Vui lòng chọn video ngắn hơn.
- ✗ Bạn không kiểm được tệp của dự án này. ✓ Bạn không có quyền kiểm tra tệp của dự án này.
- ✗ Các lượt chạy hiện ở đây khi trợ lý làm việc trong một dự án. ✓ Lượt chạy sẽ hiển thị ở đây khi trợ lý làm việc trong dự án.
- ✗ Bước trước chưa bắt đầu. Thẻ này tự chạy khi bước đó bắt đầu. ✓ Bước trước chưa bắt đầu. Thẻ này sẽ tự động chạy khi bước trước bắt đầu.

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
- A thing that "states": "nêu lý do"?
- A time window against a clock time: the judge named the problem, not the words.
- Word-for-word phrases from English, such as "Hãy mang ..." for "Bring ...", "đăng nhập là" for "signed in as", "giờ là" for "is now". Agents marked 21 of them in the second product. Only "nói" was judged.

## Use it in your project

- The words of the product win over this file: its glossary, its role names, its form of address ("bạn", "quý khách", "quý đơn vị"), the copy it already has.
- Keep a word list for each kind of text, with the style choices of that kind. Start from `words.md` in this repo: copy it into your project and change the rows. A word in your list wins over the usual word. When no list has the word, ask a person of the team; do not use one word in one place and another word in the next.
- One judge formed these habits. Another team can judge another way. When a native reader of your team marks a text that was written with this file, keep the text and the words of the reader, and change the habit in your copy.
- To add a habit: write candidates that differ in one choice. Show them to a native reader with no mark of which is which. Record the pick and the reason. Then write the habit with those sentences. Give each item enough context to write from: a lone sentence from the middle of a spec is a bad item.
- To test reviewing: give a fresh agent this file, your word list and a set of old strings, some good and some bad. Count the good ones it changed and the bad ones it left.
- To test the whole file: give a fresh agent only this file and briefs of facts in English. Let the native reader rate each passage: pass, small fix, or fail. The bar that the project version met: of 10 new passages, 8 or more pass and none fails.
- Do not add a habit that no judged sentence backs. Put it under "Not judged yet".
