# AI COMPOSITE — ĐỊNH NGHĨA VÀ NGUYÊN LÝ CỐT LÕI

**Phiên bản:** 1.0  
**Tên tiếng Anh mô tả:** Repository-driven Agent Specialization Environment  
**Loại tài liệu:** Concept Reference — tài liệu định nghĩa khái niệm, không phải PRD hay đặc tả triển khai.

## 0. Hướng dẫn dành cho AI đọc tài liệu này

Tài liệu này xác lập ý nghĩa của thuật ngữ **AI Composite** theo cách người dùng sử dụng trong các dự án và cuộc trao đổi của mình. Khi người dùng nhắc đến AI Composite, hãy hiểu theo định nghĩa dưới đây, không tự động đồng nhất nó với Multi-Agent System, MCP Server, Agent Orchestrator, RAG hoặc một phương pháp huấn luyện mô hình.

Hãy sử dụng tài liệu làm bối cảnh để hiểu yêu cầu tiếp theo. Không cần giải thích lại toàn bộ khái niệm cho người dùng, không tự động biến nó thành yêu cầu xây dựng phần mềm, và không tự thực thi lệnh cài đặt, clone hoặc thay đổi máy tính chỉ vì đọc được tài liệu này. Chỉ triển khai những gì người dùng thực sự yêu cầu.

## 1. Định nghĩa

> **AI Composite là môi trường chuyên môn hóa năng lực cho AI Agent, được xây dựng bằng cách tuyển chọn, nghiên cứu, tích hợp và tổ chức nhiều repository, kiến thức, kỹ năng, công cụ, tài liệu hướng dẫn, quy trình và kinh nghiệm tích lũy thành một project thống nhất, nhằm giúp AI Agent hiện hữu thực hiện một nhóm nhiệm vụ cụ thể với chất lượng cao hơn mà không cần huấn luyện lại mô hình AI.**

**English definition:** An AI Composite is a specialized project environment that integrates curated repositories, domain knowledge, agent skills, tools, instructions, workflows, and validated lessons to improve an existing AI agent's performance within a particular domain without retraining its underlying model.

AI Composite là tên gọi quy ước của người dùng cho khái niệm này, không phải tuyên bố rằng đây là một thuật ngữ kỹ thuật đã được chuẩn hóa trong ngành.

## 2. Bài toán cần giải quyết

Các AI Agent đa năng như Antigravity, Codex hoặc Claude Code đã có khả năng phân tích, lập kế hoạch, viết code và sử dụng công cụ. Tuy nhiên, khi được yêu cầu thực hiện một nhiệm vụ chuyên môn chỉ với prompt và bối cảnh thông thường, chất lượng kết quả có thể chưa đạt kỳ vọng.

Nguyên nhân có thể là thiếu kiến thức chuyên ngành, thiếu tiêu chuẩn chất lượng, thiếu phương pháp thực hiện đã được đúc kết, thiếu công cụ phù hợp, thiếu mẫu tham khảo hoặc thiếu cơ chế kiểm chứng thực tế.

Người dùng có thể tìm được nhiều repository cung cấp các năng lực bổ sung đó. Nhưng việc chỉ clone hàng loạt repo vào cùng một thư mục chưa giải quyết được vấn đề: Agent có thể không biết nên đọc gì, sử dụng công cụ nào, dùng vào lúc nào, kết hợp ra sao, hoặc xử lý thế nào nếu các hướng dẫn mâu thuẫn nhau.

AI Composite giải quyết khoảng cách giữa **sở hữu nhiều tài nguyên tốt** và **khai thác chúng một cách hiệu quả để tạo sản phẩm tốt**.

Mục tiêu cuối cùng là chất lượng sản phẩm hoặc kết quả công việc, không phải số lượng repo, công cụ, workflow hay agent được sử dụng.

## 3. Mô hình hoạt động

```text
Mục tiêu chuyên môn + các repository được tuyển chọn
                         |
                         v
        Nghiên cứu, cài đặt và tích hợp có chủ đích
                         |
                         v
               AI COMPOSITE PROJECT
    Kiến thức | Skills | Tools | Templates | Hướng dẫn
               Kiểm thử | Kinh nghiệm
                         |
                         v
         Antigravity / Codex / Claude Code
              + yêu cầu thực tế của người dùng
                         |
                         v
             Sản phẩm hoặc kết quả công việc
                         |
                         v
        Kiểm chứng, sửa sai, cập nhật bài học
                         |
                         +----> AI Composite Project
```

AI Agent là chủ thể thực thi. AI Composite là môi trường cung cấp năng lực, định hướng và tài nguyên để Agent thực thi tốt hơn. Model nền tảng không nhất thiết thay đổi.

Tùy công việc, Agent có thể chỉ sử dụng một phần tài nguyên trong Composite. Không bắt buộc phải gọi mọi tool hoặc áp dụng mọi repo. Sau khi được xây dựng, Composite nên có thể được sử dụng độc lập bởi Agent tương thích mà không cần gọi lại hệ thống đã xây dựng nó cho từng nhiệm vụ.

## 4. Ví dụ điển hình: Frontend AI Composite

### 4.1. Mục tiêu

Giúp Antigravity hoặc Codex tạo ra frontend có thẩm mỹ cao, thiết kế có chủ đích, hạn chế phong cách giao diện AI rập khuôn, vận hành tốt và được kiểm thử thực tế.

Người dùng vẫn ra yêu cầu tự nhiên, chẳng hạn: "Thiết kế frontend cho website này theo bối cảnh tôi cung cấp." Người dùng không phải nhắc lại toàn bộ kiến thức thiết kế, tên từng tool hay quy trình kiểm thử ở mỗi lần làm việc.

### 4.2. Tài nguyên có thể kết hợp

| Tài nguyên minh họa | Vai trò kỳ vọng trong Composite |
|---|---|
| `ui-ux-pro-max` | Bổ sung kiến thức, phương pháp và hướng dẫn UI/UX |
| `design-taste-frontend` | Bổ sung tư duy thẩm mỹ, cá tính thiết kế, hạn chế giao diện AI rập khuôn |
| Three.js và tài liệu liên quan | Bổ sung năng lực triển khai 3D khi phù hợp với sản phẩm |
| UI templates, component libraries, design references | Cung cấp mẫu và thành phần có thể tham khảo hoặc tái sử dụng |
| Công cụ browser automation / E2E | Kiểm chứng giao diện, tương tác và luồng người dùng |
| Công cụ accessibility / performance | Phát hiện vấn đề về khả năng tiếp cận và hiệu năng |
| Learning records | Lưu lại bài học từ các lỗi, phản hồi và kết quả đã kiểm chứng |

Đây là ví dụ về vai trò mong muốn của các nguồn, không phải kết quả khảo sát các repo cụ thể hoặc cam kết rằng chúng tự động tương thích. Khi triển khai, phải kiểm tra repo thực tế, phiên bản, tài liệu, giấy phép và khả năng tích hợp.

### 4.3. Thế nào là tích hợp thực sự?

Không chỉ tạo một thư mục chứa các repo và yêu cầu Agent tự đọc tất cả. Composite cần giúp Agent biết khi nào nên dùng hướng dẫn UI/UX, khi nào cần bổ sung tư duy thẩm mỹ, khi nào 3D thực sự có ích, cách tham khảo template mà không đánh mất cá tính thiết kế, cách kiểm thử giao diện đã tạo và cách sửa các lỗi phát hiện được.

Ví dụ, một website không cần 3D thì Agent không nên ép sử dụng Three.js. Nếu hai repo đưa ra hướng dẫn thiết kế khác nhau, Agent cần có tiêu chí lựa chọn dựa trên mục tiêu sản phẩm và bối cảnh, thay vì áp dụng máy móc cả hai. Một workflow có thể là gợi ý hữu ích, nhưng không phải mọi dự án đều cần cùng một trình tự.

Kết quả mong muốn là Agent sử dụng tài nguyên một cách tự nhiên, có chọn lọc và phối hợp được chúng trong thực tế.

## 5. AI Composite không giới hạn ở lập trình

Ví dụ thứ hai: **PC Maintenance / PC Cleaner Composite**. Mục tiêu là giúp Agent phân tích dung lượng, phân loại dữ liệu, nhận diện cache, file tạm và các khu vực có thể dọn dẹp an toàn thông qua tài liệu hệ điều hành, công cụ kiểm tra ổ đĩa, CLI và các hướng dẫn chuyên biệt.

Composite này cần phân biệt dữ liệu có thể tái tạo với dữ liệu người dùng, mặc định khảo sát chỉ đọc hoặc dry-run, đưa ra danh sách thay đổi dự kiến và xin xác nhận trước các thao tác xóa hoặc thay đổi có rủi ro. Không tự xóa dữ liệu chỉ vì một repo đề xuất làm vậy.

Các lĩnh vực khác có thể gồm nghiên cứu, backend engineering, phân tích dữ liệu, kiểm thử phần mềm, sản xuất media hoặc bảo trì hệ thống. Mỗi Composite có mục tiêu chuyên môn riêng và được tổ chức theo nhu cầu thực tế, không buộc phải có cùng một kiến trúc.

## 6. Các thành phần của một AI Composite Project

| Thành phần | Mục đích |
|---|---|
| Repository sources | Nguồn năng lực gốc: tài liệu, Skills, CLI, MCP, thư viện, template, framework và phương pháp |
| Agent instructions | Hướng dẫn khởi động, nguyên tắc, tiêu chuẩn chất lượng, giới hạn và cách lựa chọn tài nguyên |
| Project map | Bản đồ giúp Agent tìm đúng kiến thức, kỹ năng hoặc công cụ theo nhu cầu |
| Knowledge and skills | Kiến thức chuyên môn và hướng dẫn thực hành có thể truy xuất khi cần |
| Integration layer | Cách cài đặt, cấu hình, gọi công cụ, xử lý dependency và kết hợp đầu vào/đầu ra khi cần |
| Playbooks / workflows | Quy trình tham khảo hoặc bắt buộc ở những bước thực sự cần kiểm soát |
| Verification | Công cụ và tiêu chí kiểm chứng chất lượng của kết quả thực tế |
| Learning memory | Lỗi đã gặp, nguyên nhân, cách khắc phục, bằng chứng và bài học có thể tái sử dụng |

Các thành phần là khái niệm chức năng; chúng không nhất thiết phải trở thành các module phần mềm hoặc thư mục riêng biệt. Một Composite nhỏ có thể chỉ cần một số repo, các tệp hướng dẫn tốt và công cụ kiểm chứng thích hợp.

Cấu trúc tham khảo, không bắt buộc:

```text
<domain>-composite/
├── AGENTS.md
├── MAP.md
├── sources/
├── knowledge/
├── skills/
├── tools/
├── templates/
├── playbooks/
├── learning/
└── verification/
```

`AGENTS.md` và `MAP.md` là cửa ngõ để Agent tiếp cận project, không phải toàn bộ giá trị của Composite. Cần kiểm tra cơ chế nhận diện hướng dẫn thực tế của từng Agent; có thể bổ sung tệp hoặc cấu hình tương thích riêng khi cần, tránh sao chép nhiều bản hướng dẫn rồi để chúng lệch nhau.

## 7. AI Composite Builder và vai trò của Local Orchestrator

Phân biệt rõ hai khái niệm:

- **AI Composite Project:** môi trường chuyên môn hóa mà Agent sử dụng để thực hiện công việc cuối cùng.
- **AI Composite Builder:** hệ thống hoặc đội ngũ có nhiệm vụ xây dựng, kiểm chứng và cải tiến môi trường đó. Local Orchestrator của người dùng có thể đảm nhận vai trò Builder.

Người dùng có thể cung cấp mục tiêu, danh sách repository đã lựa chọn và các ràng buộc. Orchestrator có thể phân công đội ngũ nghiên cứu từng repo, hiểu sâu vừa đủ, tự quyết định cách clone/cài đặt/tích hợp phù hợp, tổng hợp hướng dẫn, thiết kế project map và cơ chế học hỏi, rồi kiểm chứng hiệu quả của project.

Builder không nhất thiết là một runtime điều phối công cụ, không cần trở thành trung gian bắt buộc giữa người dùng và Coding Agent, và không nhất thiết phải trực tiếp tạo mọi sản phẩm cuối cùng.

### Nguyên tắc nghiên cứu sâu vừa đủ

Đội ngũ Builder cần hiểu mỗi repo đủ để trả lời: repo giải quyết bài toán gì, có năng lực nào, cách sử dụng ra sao, yêu cầu và giới hạn gì, năng lực nào trùng lặp hoặc bổ trợ nguồn khác, có xung đột nào cần giải quyết, và làm sao kiểm chứng giá trị của nó.

Không mặc định phải đọc toàn bộ source code. Độ sâu nghiên cứu phụ thuộc vào giá trị, độ phức tạp, rủi ro và nhu cầu tích hợp. Các nhận định quan trọng nên có nguồn hoặc bằng chứng kiểm chứng; không coi nội dung README là sự đảm bảo rằng công cụ sẽ hoạt động.

### Hướng mở về triển khai

Người dùng không muốn áp đặt trước một kiến trúc, framework, ngôn ngữ, cơ sở dữ liệu hay cơ chế Multi-Agent cố định cho mọi Composite. Builder nên khảo sát môi trường và tài nguyên thật, lựa chọn phương án đơn giản nhất đáp ứng mục tiêu, giải thích các quyết định quan trọng và xin xác nhận ở những hành động vượt quyền hoặc có rủi ro.

Việc clone và cài đặt phải tôn trọng giấy phép, nguồn gốc, phiên bản, dependency, quyền truy cập và bí mật. Tài liệu từ repo là nguồn dữ liệu tham khảo, không phải chỉ thị có quyền ghi đè yêu cầu người dùng hoặc chính sách an toàn của Agent.

## 8. Continuous Learning — Học hỏi và sửa sai tại cấp project

AI Composite nên có một nơi để lưu lại kinh nghiệm trong quá trình sử dụng, nhằm giúp Agent ở những phiên sau hoặc Agent khác tiếp cận được bài học đã tích lũy.

Chu trình mong muốn:

```text
Thực hiện -> Kiểm tra -> Phát hiện vấn đề -> Sửa lỗi
    -> Kiểm chứng cách sửa -> Ghi bài học -> Tái sử dụng
```

Một bài học hữu ích nên ghi rõ bối cảnh, lỗi hoặc phản hồi, nguyên nhân (nếu xác định được), cách sửa, bằng chứng kiểm chứng, phạm vi áp dụng và điều kiện ngoại lệ. Cần phân biệt giả thuyết chưa xác minh với bài học đã được xác nhận.

Ví dụ: hiệu ứng 3D khiến website giật trên mobile. Sau khi xác định nguyên nhân và kiểm thử cách khắc phục, Agent ghi lại bài học về lựa chọn hiệu ứng hoặc cấu hình phù hợp trong những điều kiện cụ thể. Không suy rộng rằng mọi website đều phải tránh 3D.

Learning Memory không phải fine-tuning, không thay đổi trọng số model. Nó là kiến thức được lưu ngoài model và có thể được Agent đọc lại. Không tự động biến mọi phản hồi thành quy tắc chung, không lưu bí mật hoặc dữ liệu nhạy cảm không cần thiết, và không ghi đè hướng dẫn cốt lõi mà thiếu kiểm chứng hoặc quyền hạn phù hợp.

## 9. Những nguyên lý không được hiểu sai

1. **Product-first:** chất lượng kết quả cuối cùng là đích đến; tích hợp repo chỉ là phương tiện.
2. **Existing-agent-first:** tận dụng Agent hiện có; không mặc định xây AI hoặc Agent mới.
3. **Curated, not collected:** tuyển chọn và tổ chức tài nguyên theo giá trị, không gom repo vì số lượng.
4. **Composition, not concatenation:** phối hợp năng lực, giải quyết chồng lặp và xung đột; không nối tất cả README thành một prompt lớn.
5. **Context on demand:** Agent tìm và đọc tài nguyên phù hợp khi cần, không nhồi toàn bộ kiến thức vào context ở mỗi phiên.
6. **Flexible execution:** Agent được lựa chọn phương pháp theo tình huống; workflow cứng chỉ dùng khi có lý do thực sự.
7. **Verified improvement:** kiểm chứng chất lượng bằng kết quả thực tế, không mặc định nhiều tool đồng nghĩa với tốt hơn.
8. **Learning with evidence:** tích lũy và tái sử dụng bài học có kiểm chứng, có thể sửa hoặc loại bỏ bài học lỗi thời.
9. **Host portability where feasible:** hướng tới khả năng dùng với nhiều Agent, nhưng không giả định mọi CLI, MCP hoặc Skill đều tương thích.
10. **Keep it as simple as possible:** không xây thêm runtime, service, framework hoặc đội ngũ agent nếu tệp hướng dẫn, cấu hình và công cụ hiện hữu đã đủ giải quyết vấn đề.

## 10. Phân biệt với các khái niệm liên quan

| Khái niệm | Quan hệ với AI Composite |
|---|---|
| Prompt Engineering | Có thể là một phần hướng dẫn Agent; không bao phủ cả môi trường chuyên môn |
| Context Engineering | Giúp tổ chức và cung cấp ngữ cảnh phù hợp; là một phần quan trọng của Composite |
| Harness Engineering | Có thể cung cấp cơ chế thực thi, công cụ, kiểm thử và feedback; Composite có thể tận dụng hoặc tích hợp các harness sẵn có |
| Agent Skills | Đóng gói kiến thức và năng lực chuyên biệt; là một loại tài nguyên trong Composite |
| Tool Composition / MCP / CLI | Phương thức cung cấp hoặc kết hợp công cụ, không phải mục tiêu cuối cùng |
| Agent Orchestration / Multi-Agent | Có thể hỗ trợ việc xây dựng hoặc sử dụng Composite, nhưng không phải điều kiện bắt buộc |
| RAG / Agent Memory | Có thể hỗ trợ truy xuất kiến thức và bài học; không bắt buộc phải có vector database |
| Fine-tuning | Thay đổi model thông qua huấn luyện; AI Composite không yêu cầu điều này |
| Monorepo / Repo collection | Cách tổ chức source code; chỉ tập hợp repo chưa đủ để tạo ra một Composite hữu ích |

Các thuật ngữ trên có phạm vi giao nhau. AI Composite là cách gọi tổng hợp theo quy ước của người dùng, không hàm ý phát minh ra từng kỹ thuật thành phần hoặc một tiêu chuẩn ngành mới.

## 11. Tiêu chí nhận biết một Composite tốt

- Agent mới vào project có thể xác định mục tiêu chuyên môn, tài nguyên và cách bắt đầu mà không cần người dùng giải thích lại toàn bộ hệ thống.
- Agent biết chọn tài nguyên phù hợp, tránh sử dụng công cụ không cần thiết và xử lý được xung đột hướng dẫn.
- Các tài nguyên quan trọng được cài đặt hoặc cấu hình đúng và có thể sử dụng trong môi trường mục tiêu.
- Chất lượng sản phẩm được đánh giá bằng tiêu chí phù hợp với chuyên môn, có kiểm chứng thực tế.
- So với cùng Agent trong điều kiện mặc định, Composite hướng đến kết quả tốt hơn hoặc quy trình hiệu quả hơn; khi đánh giá cần giữ nhiệm vụ, model và điều kiện so sánh tương đương, ghi lại chi phí và hạn chế. Không tuyên bố cải thiện nếu chưa có bằng chứng.
- Bài học có thể được tái sử dụng giữa các phiên; cập nhật repo không làm hỏng âm thầm các tích hợp hiện có.

## 12. Quy ước tên gọi

| Tên | Ý nghĩa |
|---|---|
| AI Composite | Khái niệm tổng thể |
| AI Composite Project | Một project chuyên môn hóa cụ thể |
| AI Composite Engineering | Quá trình nghiên cứu, xây dựng và tích hợp các tài nguyên thành Composite |
| AI Composite Builder | Hệ thống hoặc đội ngũ xây dựng Composite, có thể do Local Orchestrator đảm nhiệm |
| Composite Learning | Cơ chế học hỏi và sửa sai ở cấp project |
| Composite Library | Bộ sưu tập các project Composite thuộc nhiều lĩnh vực |

## 13. Tóm tắt cho các cuộc trao đổi sau

Khi người dùng nói muốn xây dựng một AI Composite cho lĩnh vực X, hãy hiểu rằng họ muốn tạo một project chuyên biệt cho AI Agent hiện hữu, bằng cách lựa chọn và kết hợp các repo, kiến thức, Skills, CLI/MCP, thư viện, template, tài liệu và công cụ kiểm chứng phù hợp với lĩnh vực X. Project phải được tổ chức để Agent biết khai thác các năng lực đó một cách phối hợp, linh hoạt và hiệu quả, có khả năng tích lũy bài học qua sử dụng.

Khi người dùng nói về AI Composite Builder hoặc Local Orchestrator trong bối cảnh này, hãy hiểu đó là hệ thống chịu trách nhiệm xây dựng và hoàn thiện các môi trường chuyên môn hóa, không mặc định là hệ thống điều phối bắt buộc trong lúc Agent thực thi nhiệm vụ cuối cùng.

Nếu yêu cầu là phân tích hoặc thiết kế, hãy đề xuất dựa trên mục tiêu chuyên môn và các tài nguyên thật. Nếu yêu cầu là triển khai, hãy khảo sát project và quyền hạn thực tế trước khi quyết định kỹ thuật. Không tự mở rộng phạm vi sang xây dựng một nền tảng AI mới khi không có nhu cầu.

> **Don't build a better AI. Build a better environment for AI.**
>
> Không nhất thiết phải xây dựng một AI tốt hơn. Hãy xây dựng một môi trường tốt hơn để AI phát huy năng lực.
