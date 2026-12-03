# 智能纪要：Project Progress Discussion 2026年12月2日

> **原始记录 · 逐字转写**　|　会议时长 55 分钟　|　2026-12-02 13:53–14:48 (GMT+08)

| 项目 | 内容 |
| --- | --- |
| 时间 | 2026年12月2日（周三）13:53 – 14:48 GMT+08 |
| 地点 | 天津市滨海新区泰达街道信环北街35号 渣打科营中心 |
| 主题 | Bank Guarantee（银行保函）系统开发进展同步 |
| 参会 | 说话人 1–7（含 Ethan / Harry / Michael / Jimmy 等） |
| 来源 | `智能纪要：Project_Progress_Discussion_2026年12月2日(1).pdf` |

> [!NOTE]
> **本文件说明**
> 1. 以下为会议**原始逐字转写**（对应 PDF 的「原始记录」标签页），除第 5 条所列名称更正外，内容未改写。
> 2. 说话人编号由转写系统自动分配，**非真实姓名**；相邻说话人偶有合并，
>    可通过「Hi, Ethan」「Hi, Harry」这类称呼语判断实际发言人。
> 3. 原 PDF 在 48:30 处导出中断，末句为半句，属源文件限制。
> 4. 业务逻辑的可视化梳理见另一份文件 `..._总结.md` 的「补充解析」章节。
> 5. **名称更正（用户提供，2026-12-03）**：转写中的 `Josie` 更正为 `JonC`；`yisen` 更正为 `Ethan`。以上为**已废弃的旧名**，正文不再使用。**全组仅一位 Ethan**：原有的 `Ethan` 与由 `yisen` 更正而来的 `Ethan` 是同一人，00:53 段中两次出现均指他（该段合并了多人发言，非两位同名者）。术语代码 `CSG` 更正为 `CHG`（charge 的缩写），旧代码已废弃。 系统名统一为 `S2BNG`（旧写法 `S2B&G` 及 `as to BMG` / `s to B and g` 等 ASR 拆写已统一）；人工通道 `OTC` = Over The Counter，柜台提交。 系统名 **iDove**（单证/影像系统）：转写中的 `idow` / `Ida` / `IDA`，以及本导读曾推测的 `iDOC`，均为误写或推测写法，正文已统一，旧写法已废弃。

---

### 说话人 1 · `00:06`

and so recording is started. Morning.

### 说话人 2 · `00:10`

Let me share my screen.

### 说话人 2 · `00:37`

Okay, so I think Cindy is take leave from now to until the next year, again of the next year so we can start our meeting. Okay.

### 说话人 3 · `00:53`

Hey. Hi, Ethan, you first. Hi. Hello. Still working on the charges story. Yesterday, I give a review of my 2 PRS and fix some issues after something, some bugs about the DOC save. And I can save normally. And I saw the review issues from JonC. I'll check today and to fix the fix them. And then and I will ping JonC. I'm still working on this story. After this, I'll do others. So. After this, I'll go to the, like the stories that's probably not in that queue. Okay, so for the demo, I think, Ethan, you already finish the UI part of the charge tape, right? My charges can, can, the time can be, can save charges.

### 说话人 4 · `01:57`

Okay, okay, okay, then I think it's one. Okay, then to the other one. Hi, Harry. Hi. So yesterday I implement in my local environment for the AML, the stuff in the compliance module. And I also tested the from the UI to the from the UI for the whole compliance workflow part and use a different parameter settle in the. In the AML stuff to test the different compliance status. And it's working on my local. And yeah, sorry. Okay.

### 说话人 4 · `02:52`

And today I will, I'll try to commit this, try to organize and commit these changes and. And if I, yeah, if I have extra time, I will, oh, I will fix the data setup provided by Sunil for the product module. That's all from me. Okay, so even I think the part of compliance which you do of the AML, we commit into the Dev 12.

### 说话人 2 · `03:21`

The whole life cycle so far is not, cannot be use. So that's mean in the depth 12 regarding the AML part is still used mock data right? In the. No, not no. So sorry, let me clarify. It cannot be deployed to depth 12 because there is no gateway. Yeah, so the data is not marked.

### 说话人 1 · `03:43`

The gateway is mock. So when I say that, because I, there could be a misunderstanding. So that's why let me clarify. We create the data from registration via UI. Everything is legit. Nothing is mock. However, when we submit the email, of course, we cannot ask the actual email system to be in our own depth 12. So it has to be mock. But then. Gateway that is supposed to send our AML screening request to the actual AMC.

### 说话人 1 · `04:09`

Hi, hi, sunny. Good morning. Hi. Hi. Alright. Can I just continue to do, do you mind? Yeah, this one. Okay. So since that connectivity or that connection only allows one active connection on a non prod at any given time. It is reserved for. OPD or UAT. However, dev, I mean, Gateway has a stop that can stop all these request. Unfortunately, at least for Release 12 or Dev 12, gateway is not yet accommodating any requests. They're focusing on our 11 right now, right? So we have to mock their response according to our difference test case and test scenarios. And you cannot mock 3 gateway in Dev. And therefore, we need to run those mock gateway into our local. That's why we need to present in our local for those that requires gateway stops.

### 说话人 1 · `05:01`

So this, the distinction in in just to recap the distinction is we sh, we must not. Mock any data registration has to go through the UI proper flow. If there's something is broken, let it surface. We need to fix that. The only thing we need to, and let's not, probably it's not a good term to say, it's mock.

### 说话人 1 · `05:24`

The only thing we can do is stub, not mock stub is that. There is a. Gateway or a program that is working as a gateway that will give you a stub response as fixed response depending on the parameter you set it up. If later I'll show it what I mean, I think I showed these guys to you. If not, I'll show it later. I think I showed it. Yes, I already show.

### 说话人 2 · `05:54`

So that's what I mean. So, Mark, it's not, but stop. Yes. Okay. Go ahead, Simon. Okay. So, oh yeah, the Harry, regarding the points from the Zhuang Xi, I think the there we don't have any concern regarding the gateway. So far, in the default, we will use the mock. And for the registration data, can you help confirm we use the stop date or we use the real registration data? Because all the data used for the comple, all the transaction data.

### 说话人 4 · `06:37`

Used for the compliance are all operated by the UI. I mean the by the registration upstream data performed by UI. Okay, okay. Thank you. That's great. And I have another question. So in your compliance screen, you already created the submit the button.

### 说话人 2 · `07:00`

Do you create the submit the button for that one? So that means this some, this submit the button will use the real registration data and to call the mock gateway to run the complex flow. Yeah, the check, I mean the policy check, etc. Yeah.

### 说话人 4 · `07:22`

Okay, okay, understand. Thank you, Harry. But what I want to mention is that, I think Zhong Si already mentioned me before, is that the registration data or the transaction data in current main branch. Has missing the BVE property. And when I create the BVE property for the that data, it will show some the error. So currently in my local, I use the copilot to give me some the hot fix, but I don't know whether it whether that fix is a good solution to fix that. Part because the parties module, I didn't know much knowledge for that. So I just discuss. Sorry, give me the, show me, advise you what to do. Show me later. Oh, okay. Yeah, okay. I will show you individually. Yeah, yeah, yeah. Okay.

### 说话人 5 · `08:24`

Okay, thank you, Harry. Okay, then we move to. Okay, hi, Michael. Yes, I was working on the exceptions yesterday, the blocker 1. Yeah, I still didn't find a good way to do the integration test yet. And yesterday we have a demo. So there is some parties. You can see you. I am just changing the labels. Well, for the country, look up, drop down, and the search by big code. Actually, we already have a search by big code is upper in the upper top of the page. So we can discuss with later how can we. Do this big code look up. Yeah, and I'm working on the parties labels for now and trying to do the real stuff for the military and also the country incorporate country to country replacement. Yeah, I hope we get it quickly done today for the label, the first.

### 说话人 6 · `09:28`

Okay, I'm sorry. I'm sorry. So, yeah, so thanks. Okay, you're working on this party screen. Can you please ensure that, okay, all the schema values, okay, for the party screen label name are exactly in sync? As for the ILC environment. Okay, yeah, I will do the comparison again. Can, is it possible to have this, okay, by today, end of day, and once, okay, you're done. Okay, can you please confirm me? Can you send me? Yeah, we do. Yeah. Okay, thanks. Thanks. Thank you.

### 说话人 2 · `10:13`

Okay, thank you, Michael. So, Michael, regarding the exception UI, is that ready in the our dev 12? Just only for the UI? I'm not sure. I think, let me check. I have the PR send out. But then it's fine. I just think if the UI part is ready for the exception, then I think maybe before the demo, we can put the UI part into the Dev 12 if it's still in the working, then I think we no need to push on you. Thank you. Yeah, the UI.

### 说话人 5 · `10:49`

should be there, but they don' t have exception data. I created in my local for the data. but。

### 说话人 2 · `10:56`

I think it's fine if the UI is there. I even, and there's no data, we can show the UI to make the Helix all the screen section in the integration. Then I think the testing team can be do some demo better. Okay. Okay. Let me check with easy or later. Okay. Okay. Thank you. Okay, then we move to multiplier. Okay.

### 说话人 5 · `11:20`

Okay. Hi. You like, yeah, I'm currently trying to deploy what I have a demo yesterday for the Dev 12 and today I will continue on the fix the feedback from Sunio and Cindy.

### 说话人 2 · `11:39`

And I will contact Cindy to help to prioritize the feedback. And I do my best to reflect all the feedback. Okay, for the Friday demo. Okay. So I think Cindy is take leave from now until the early of next year. So maybe if you have any query, we can check with sunny together. Okay. Okay, yes, please. Eh, if you're having any body clarifications that you have, please let me know. Okay. Okay. Okay. Okay. Okay. So you like, because I think yesterday, Sunio and Cindy request one business scenario, which you need to help deploy them into the Dev 12. Then the testing team can use it to show the demo on the Friday. So maybe later if the any query from the, as your side, we will help him to set up something in his local or in their 12. Okay, thank you. Sure. Yeah, one question. Okay. Did sendly send? Okay, that the one test scenario which I was talking, okay, for the Friday, then.

### 说话人 5 · `12:48`

For you mention yesterday. Yeah, just a simple case for issu scenario, correct? Yeah, issu. Yeah, I will contact one. Yes. You like, yeah, I discuss with Asia. Let's see how we. Okay.

### 说话人 2 · `13:08`

How we can, yeah, how we can make a scenario for that, right? ISS your case. Okay. Okay. Okay. Okay. Okay. So, Sunyao, I think base on Eli updates the code already deployed into the DEV 12. Regarding the support, your scenario, which you expected at yesterday. And to show to the oven on the Friday. Okay, so the next step is connect with the testing team to make sure they can use the UI to do the demo, to do the correct demo. And on before the Friday, they can use it smoothly. Then there's no issue on the Friday. Okay.

### 说话人 6 · `13:49`

Okay, okay, good. I'll speak to Azel, okay, to provide me. That's not the whole objective, is that? Okay? Registration. Okay. And then data input. Okay, see the some basic, okay, validation and having this, okay, contingent entries raised based on the that the amount of computation I could. And at least, okay, that we should show. Okay. Okay. Yeah, that's the minimum. Okay. Okay. Okay. Thank you. Okay.

### 说话人 6 · `14:22`

Next. Hi, Ellen. They must be exactly same as that of the Inc and work. Alright, unless until we have stated in the BRD for any change. Okay. And when you're creating, okay, those UI, okay, and the back end table schema values, validation, etc. Okay. I expect that would also be copied as per the ILC, right? Okay. So, yeah.

### 说话人 7 · `14:52`

Okay, okay, thank you. Then we move to do you? Yes, I know. Hey, hi. Hi, Jimmy. Yesterday I did some change to the Sprint 25. I move the UI side from 24,25 to Sprint 24. Currently I yesterday I was working on the UI to display the journal by calling the real back end API. Let me share my screen. You can see a brief guess. My screen. Yes, I can see.

### 说话人 7 · `15:20`

Yeah, before yesterday is using the mock data to display some demo for the journal. So far, I replaced with the real back and data, even though the data is mocked by my co co request. But now it can display the list and detail now. But from my side, there's one question I need to discuss with you offline about how to how the processed journal comes from. I did some research yesterday by the.

### 说话人 1 · `15:56`

AI from the LC, existing LC code, but there's still some open question, so I need to go through it. So pro process, sample of process journal and correct me soon if it's wrong. Plan sample of process journal entries. Charges are processed journal because it is computed base on factors.

### 说话人 6 · `16:17`

So that is process requested. Yeah, I'm assuming from the name is this is client initiated. This is the value he's trying. Okay, let me clarify. Yeah, go ahead.

### 说话人 6 · `16:31`

This process journal is okay based on the data, right? System is raising the. Accounting entries, okay, whether, okay, the accounting entries are of any category, right? Or you're having the journal type here, right? So it may be for the underlying, okay, if it is an asset transaction, maybe asset entry in our case, okay, contingent entry, okay, some charge entry, all those, okay, charge entry are raised, okay, based on the. Charge screen, whatever is okay.

### 说话人 6 · `17:08`

Basically system has okay, picked up the charges, got okay, the computation from CPM, then the charge entries are raised here. Okay, so Process Journal, yes. Okay, so Process Journal shows, okay, everything okay. All the accounting and this with system has raised request journal. Is that okay? Wherever any override is required, okay, that will be the request journal.

### 说话人 6 · `17:37`

Okay, manual otherwise, okay. Yeah, yeah, this is okay. Basically manual intervention for any type of entries, right? And as for the code base. I think there are, okay, certain restrictions also. Okay, what user can raise or what user can raise, for example, okay, in the charge screen, can you go to charge screen for a minute?

### 说话人 6 · `17:58`

Charge in the no, in the left and panel itself. Okay. In the deal you're having. Okay. No, you. In the transaction. Yes, yes, yeah. Charges. But there's no data.

### 说话人 6 · `18:13`

So if you see, okay, for the charges, okay, when, okay, the maker, okay, basically submit, see how this system is working. Okay, maker is basically capturing the data. Then maker submits, okay, checker validates, right? And then system is making call. Okay, it is checker is just okay, validating what maker has updated. No charge entry, no general entry at that point in time. Okay.

### 说话人 6 · `18:51`

Then system makes, okay, a call, okay, for charges. Okay. As for the param table setup that which charge code okay, to be picked up for this product and step right.

### 说话人 6 · `19:05`

And for all those okay charges, it makes a call to CPM to. Okay, get the pricing. Okay, and then, okay, there are two APIs. Okay, one is for the pricing inquiry. Okay, and second is, okay, the Charge Compute API.

### 说话人 6 · `19:25`

Okay, so these two are okay regard one by one. Okay. In charge compute API, okay, the CPM will advise, okay, the charge amount computed for which the accounting entry has to be raised in the, okay, basically the data will be in the charge screen that we charge code, what is the amount, etc. We. each currency, the accounting entry will be raised in the journal screen. OK.

### 说话人 1 · `19:57`

but in the process request.

### 说话人 7 · `20:00`

Yes, okay. Yes, yes. So from the journal, okay, let me open it. So yeah, there's no. Okay, so the system will return the process journal. The only thing I can do is to receive it and after the com, com compute, computing display here, right?

### 说话人 6 · `20:23`

Yeah, that is only for charges, not not for the only for charges. Basically, contingent entry are okay. Basically, system itself is okay raising okay based on the liability entry. So the this saga, the activity is that okay. Data input by maker checker. Okay, verify and system. Okay.

### 说话人 6 · `20:51`

Does this, okay, block 1 completion as part of the Block 1 completion itself, okay, is basically charge entry and, okay, this process journal, okay. And in that okay step itself, it also raises okay, for the swift and advice of preview. Okay, we have not yet, okay, worked on the Swift advice and preview, but okay, you should copy the same data, the same code, okay, as from the ILC. Okay, we will. Okay, once, okay, you are through. Okay with that? Okay, we will, okay, let you know.

### 说话人 6 · `21:28`

Okay, in which, in the parameter table, okay, there is, okay, one for one preview advice and swift message. Okay, basically param table setup. Okay, for the preview generation. Okay, okay. As far as, okay, the manual charge entry is concern. son, OK, maker can。 Okay, make that in the exception handling.

### 说话人 6 · `21:53`

So generally speaking, okay, what is okay, basically our entire process, okay, because few things we are missing, okay, we are still working when, how, okay, my registration will happen. Okay, ideally speaking, we will receive the data from up a stream S2BNG. Right? When we receive from the S2BNG, system will do the auto registration and based on this domain API system will auto populate the data, right? Okay.

### 说话人 6 · `22:28`

When system is auto populating the data, there is no make a checker. System is okay doing both the things, right? Okay. System is auto populating. Picking the validation, okay, and creating, completing the, okay, basically block 1 activity, right? If there is, okay, any issue, any validation failure in block 1, okay, then. And it will stop and move the deal into the maker exception, then only maker is having, okay, basically option to data correction, data input.

### 说话人 6 · `23:07`

Okay, and from maker exception, it will go to the checker exception checker, okay, will validate, okay, whatever. Okay, the maker has. Basically made the necessary changes and then, okay, once a maker checker okay, confirm, then system will re executed.

### 说话人 6 · `23:27`

Okay, block 1 is successful, it will move to block 3. Block 2. Block 2 is successful, it will move to Block 3. Block 3 is successful, it will move to Block 4. Okay. In the first instance itself, it may be that block 1 is successful, but okay, block 2 is having some failure.

### 说话人 6 · `23:44`

It will again move to the exception queue. It may be that block 2 is successful. Okay, and deal is depending for, okay, am approval or sanction approval, right? That happens in block 2. Okay. If that, okay, basically a receipt, okay, system will automatically go for the next block. That is how the current functionality is there.

### 说话人 6 · `24:08`

Yeah, so that way, okay, that is okay. Basically will receive from the S2BNG similar way. Okay, we are working, okay, for the over the counter and email submission. Then, okay. it will have the data OCR. so, what will happen? OK, if email is received from the customer.

### 说话人 6 · `24:30`

Or customer is submitting the manual application form, they will be the registration done by Trade Operations user manually after registration is done. Okay, for the then, okay, document. Okay, say it is over the counter paper submission after registration. Okay, operations will. Do the document scanning. Okay, once, okay, they do the document scanning system will move, okay, those scanned images, okay, with the registration detail to a system called iDove. Okay, all that integration announcement need to be there.

### 说话人 6 · `25:13`

Okay, in 2, one, two, those things will happen. Okay, so once, okay, it is moving to iDove will send, okay, to one of the system for source in source, okay, it will have the OCR, okay, basically it will extract the data from the underlying client application guarantee. Okay, draft. Okay. And maybe some other document once.

### 说话人 6 · `25:40`

Okay, the data extraction is there, open source. Okay, it will then move the data to iDove. In iDove, okay, if there is, okay, system will assign, okay, what is the confidence level? Okay. For the data extraction. Okay, if that confidence level is high, okay, from iDove, it will basically populate the data automatically into a Trade Express, okay, in the deal.

### 说话人 6 · `26:10`

And then similar process, okay, that one data is populated, it will execute at its own block one. Okay, or block 2 or block 3, block 4, any validation failure, it will move. Okay, deal to the exception queue. Okay, if the confidence score is low, okay, in iDove, it will have the maker checker in iDove, okay, where trade Operation Digitizer will review and take the decision. Once they confirm, then, okay, data will flow to the Trade Express and it will populate the data. That is the.

### 说话人 6 · `26:46`

process, okay, we are going to have, okay. so, we are missing, okay, that S2BNG integration, okay, which basically once, okay, we're basically working on that. We will integrate. So in the meantime, what, okay, is the interim, okay, we're doing the manual registration and manual data input here, right? Okay, once, okay, when we're doing them, that manual data input, okay.

### 说话人 6 · `27:12`

Our exception process. Okay, we need to still handle that. Okay, it is basically maker is doing the manual input. Manual input means, okay, user will capture the data in general and guarantee party and guarantee and SBLC details. Alright. Once okay, maker is okay, basically submitting, it has to go to the checker for the validation.

### 说话人 6 · `27:39`

After checker has confirm, then okay, system will auto do the block 1. When system we is doing the block 1 at that point of time, okay, all these charges, entries, journal, etcetera, are raised. And if there is any validation failure, it comes back, okay, to the maker exception queue. That is the process. Okay.

### 说话人 6 · `28:02`

Okay. Okay. Got it. Okay.

### 说话人 6 · `28:16`

Those integrations are not there. Okay, we're okay, Johnson is aware. Okay, we're working on that. Then, okay, our process, okay, will be basically unified as per okay, I exactly as for the I'll see process. Okay. So my request is that, okay, whatever a whatever the code, okay, are copied. That must be anything which is okay from my LC. You are copying it. It must be complete in all respect, whether, okay, from the UI back end, okay, table schema validation, there must not be any gap, okay, otherwise, okay, if we are doing okay, partly it is going to create okay, problem. Right. And please ensure that, okay, it is on exactly on as is basis.

### 说话人 6 · `29:04`

Okay, wherever we have stated in BRD of in the feature document that, okay, what is the change in any UI or any functionality that we have incorporated? Only that change you can need to be there. Otherwise it will be completely. As for the Inc, okay.

### 说话人 6 · `29:21`

So for the issuance, okay, we have made, okay, as per feature, the changes only in two screen. One is, okay, general screen, okay, some small change, right? And another is okay, which is a big, okay, that okay, our guarantee details, right? I'll see having the I'll see detail that is fully replaced, okay, by guarantee details. Rest of the UI's functionality remains as this basis.

### 说话人 6 · `29:51`

Alright, okay, okay, okay. Alright. So let me know, okay, if any clarification is required, please ping me anytime. Okay. Okay, sure. Okay, thanks. Yeah. Okay. Another update from my side is that.

### 说话人 7 · `30:08`

I need to the E2 testing, as Johnson mentioned, we need to from the registration to to the end to the charge and to the journal, not from Chrome. So yeah, today I need to do some cons solid testing, what I'll present on Friday, Thursday. So these charges, right, I'll, I'll, what I'll do is I'll create a registration.

### 说话人 1 · `30:29`

It's supposed to all the way call. There's two things. One is that no exception. I'll do that first. It will call CPM based on reference data, charge setup, and then it will, cause CPM will come with the amount and then it will show on the charges plus on the journal. Second scenario, whereby the account that I will use the charges is USD, but the account only has SGD. So it will be on exception. So I will do an ad hoc. No, what happened? Yeah, what happened? Tell me. Yeah, what happened? Okay. When the charges are raised.

### 说话人 6 · `31:11`

Right. Okay, so the thing is, okay, when suppose, okay, I'm having but guarantee charges, say one. thousand US dollar, OK? Cha guarantee charges, okay, will be in the same currency. as that of my guarantee, OK, amount.

### 说话人 6 · `31:30`

Okay, in the same currency, right, then there may be, okay, some swift charges, for example, okay, we're sending empty 7,60, okay, for each of the charges, okay, as per the charge, okay, setup table we're having, okay, that whether charges need to be recovered upfront or whether charges, okay, will be recovered at a later stage. Or whether charges need to be recovered on periodic basis. Okay. If charges are recovered upfront. And secondly, there is one more important, okay, from the accrual amortization perspective, what is the category of charge, whether it is a risk based charge or non risk based charge, right? Okay, so now.

### 说话人 6 · `32:14`

Once, okay, the charge is raised. Okay, suppose, okay, bank guarantee charges in block 1 once, okay, the data is validated, okay, in Block 1 first, okay, the system need to trigger charge inquiry API to CPM. Okay, because pricing will be given by CPM. CPM is having the functionality. Okay, that based on the customer, okay, led, which okay, is to be populated in the API and the product and charge code first, okay, CPN will search, okay, whether there is any client special pricing. If there is a client special pricing, it will provide, okay, that special pricing in the response message.

### 说话人 6 · `33:00`

If there is, okay, no client is special prices in CPN, then it will default, okay, these standard prices and send, okay, that in, okay, response message once, okay, the response is received, okay, in TX, okay, that need to be populated in the respective, okay, back end tables. Okay, for the. Pricing. Okay, some of these, okay, we don't show in the UI, okay, but these are in the back end table for usage in MIS, as well as, okay, in the advices.

### 说话人 6 · `33:34`

Okay, once, okay, this response is received, then system need to trigger the second API called the Compute API. Okay. In that compute API. Okay, it need to populate the data. Okay, so there will be data mapping in both Inquiry API and the Compute API. Okay, and then, okay, it will go to CPN now, will do the computation in the previous, okay, inquiry, it might just have given.

### 说话人 6 · `34:08`

Okay, that bank guarantee commission is 1% per annum, minimum hundred dollar, maximum thousand dollar. That's it. Okay, but in compute API, it will give the exact amount computed for respective charge code. So it will return, for example, the bank guarantee. Commission amount is okay. Us dollar 750. Okay with that, okay, computed amount.

### 说话人 6 · `34:36`

Okay, then it need to be recorded in the charge screen. Okay, and based on this record, okay, in general screen, the accounting entry will be raised. Okay, now, okay, whether, okay, it is upfront. Okay, a friend means, okay, it need to debit to customer account. Okay, right. So customer, how the system will know which customer account.

### 说话人 6 · `35:00`

OK, again, there is OK. On, I'll say there's a logic, okay, that system need to pick up. Okay, as for the customer default setup or if in transaction level there is, okay, some such instruction coming from up a stream which is saved in the account instruction screen. Okay, if nothing, no such instruction system will take, okay, from the client preference. Okay, what is the currency default?

### 说话人 6 · `35:28`

Okay, preference or if there is no currency default preference overall. Okay, default preference. Okay, so if the account currency and charge currency is same, I'll raise, okay, the accounting entry, debit, okay, customers. And so say US dollar account. And credit the Okay Fee Income account. count, right, and OK, there will be OK, another OK, in a general screen, there is OK, one section, one tab, OK, core banking. so, wherever, whatever the amount is debited to customer, OK, that will also get OK, basically consolidated, and OK.

### 说话人 6 · `36:07`

Amount. Okay, for the core banking debit. or credit part, okay, will appear in the core banking tab also, right? if there is okay, account currency is different. For example, my charge is us dollar 7 fifty, but current customer account is in sing dollar. It means, okay, there is an exchange. Okay. for exchange, OK, conversion is required. in that case, OK, for charges, OK, similar to ILC, system need to trigger API, OK, to S2BX, OK, it is OK, Treasury system, S2BX, system need to trigger, OK, that also happens, OK, in block one, OK, as part of this entire, OK, process completion. if there is any conversion, then system will。 OK, trigger s to b h API, and get the exchange rate. so, for example, USD to SGD.

### 说话人 6 · `37:13`

S, 2, b, x, confirm the weight of, say, 1.3. Zero, OK. in that okay charge screen and general etc. OK, it will record, OK, in the back end table that effects rate 1.3, it will also。 Give, okay, what is the contract number? Okay, okay, that will be recorded. It will also, okay, basically need to be recorded that it is as to be x ray and not the contract rate.

### 说话人 6 · `37:39`

Okay, so this is straight through the user does not need to be informed that effects is happening in the background. No need. It's all auto. Okay. It's all auto. Okay. Okay. Then that's the something I haven't done. Okay.

### 说话人 6 · `37:52`

So there is, okay, when this s to B x rate is there, okay, it is in two process. Okay, in the process one. OK, we get the, OK, we, we call the request for quote, RFQ, OK, that API is triggered, and we get the rate, that rate is provisional, OK. once, OK, we are in block four, OK, at that point of time, we need to send the con, base。 Typically another API to s to BS, okay, where we confirm the rate. Okay, that API is called, okay, first one is RFQ request for quote. Second one is called, okay, I think. some DFQ or something, OK? for what they mean, OK?

### 说话人 6 · `38:39`

so, so that API is triggered again, OK? to s to bx, OK? thereby, OK, whatever the exchange rate, OK? that, OK, we get the confirmation that, OK, there is no change. if there is a change, my accounting entry again has to be recomputed, OK? because 1.3 may become 1.29 or 1.31, OK? right? all these happens, OK? for the FX rate, OK? trigger etc. everything happens, I think in block four itself, OK? OK, not in block one. OK, just for your information. That is FX conversion. OK, when the block one, OK, you are getting the charge. OK, you will just OK, re- record the charge, but the actual trigger for the S2BX, OK, happens in block four only. Okay, like your E. B. B. S. Okay, posting will also be in block 4.

### 说话人 6 · `39:35`

So in block 4, you're having the inquiry and posting. Three things are there. Okay, E, B, B, s, L, t, P, and s, 2, b, x. All these, okay, first, okay, inquiry, then, okay, based on that inquiry, the respective, okay, accounting entry completions are there.

### 说话人 1 · `39:52`

And then, okay, if everything is fine, then one by one posting. Okay. Okay. This big thing. Okay. So let me create a registration now. No, what will happen is, because I'm running this, if you see, this is a charge stuff. So what is this is stopping is gateway communicating to CPM. So when I create a registration, lock 1 is processing on the background at the part of it. What it will do is like what you said, it will trigger this endpoint. It's supposed to be gateway endpoint. It will get the pricing from CPM once it comes back. Like you said, it will save on the corresponding tables. And then it will call a, make a second call based on that information and do the charge compute. So this is as for, I'll see like what you said, it's the same.

### 说话人 1 · `40:45`

Yeah, so that's what gonna happen in my presentation. And if everything is successful, you should be able to see on the journal. Yeah. Okay. So that's the expectation. Let's do this. I s I s G customer. I have a valid customer here.

### 说话人 1 · `41:17`

Yeah, yeah, correct, correct. So I'm just basing the L I. D. Yeah, correct. And then this is, let's say on the C, I need an amount s, G, d 1119 mix 4. You have not selected currency.

### 说话人 1 · `41:37`

Oh, correct, correct. Alright, register, copy this here and request status. Hey, see in the this background, once this comes back, that means CPM has come back to us. We can take a look at the charging. No, but CPM is not at this point in time. Hey. CPM. Okay, if there's is a part of the block 1, there is not at the registration, the Assumption, Sunil, and correct me if I'm wrong, if the data input has no exception, it will go to check for charges, right? No.

### 说话人 6 · `42:22`

But okay, you have just done the registration. There is no data input, right? Once, okay, system is doing the data input. Okay, if you have already, okay, populated the data after registration, then okay, system will trigger. Okay, block 1, right? Only block 1. Okay, that inquiry and compute APIs are triggered.

### 说话人 1 · `42:48`

Not so, not registration. Okay. So in this case, I think what you're saying, what I'm missing is that the after registration, it should stop because a data entry is required, correct? Right? Correct. Data entry on some of these tabs, right? Because, okay, why data entry? Because when we're completing the charge.

### 说话人 6 · `43:11`

Right, then lot of things are required. Okay, what is my effective date of the guarantee? What is my claim expiry system? OK, when we are triggering the compute API, OK, it will, I will charge, OK, for example, my guarantee amount. Is a one leg, okay? And my commission, it pricing is 1% by them and I'm having my issue effective to expiry is 6 months.

### 说话人 6 · `43:42`

Okay, so what it means, okay, 1% I offer one leg I will get okay, 500 dollar as a compute charges. Okay. Without the data input, how I will get right? Okay, so I need to have the data, okay, input completion, okay, in the guarantee tab. Okay, because, okay, this amount, okay, may have some tolerance, etcetera. So whatever the total liability amount based on that only, okay, and plus, okay, what is my. Effective date and the claim expiry date, then I will have the charge compute, right?

### 说话人 6 · `44:19`

Similarly, okay, similarly, okay. I will have some conditional charges, okay. for example, if my。 Client is requesting to issue the guarantee based on Swift. Okay, message is a delivery mode. Okay, if it is Swift, then okay, it need to trigger my swift charge. If it is okay courier, it need to trigger courier charge.

### 说话人 6 · `44:47`

Okay, so that okay, how, okay, swift and courier charge. Okay, that we have not yet. Okay, created. Okay, right. Okay. Those logic. Okay, I'm working. Okay. On the charge BRD already. Okay, that okay, we will take later, but at least, okay, bank guarantee charge. Okay, from the CPM. pricing, OK, and compute API perspective, all that, OK, once basically this data input is done, OK, maker checker done, then, OK.

### 说话人 1 · `45:20`

Basically, block 1 is okay, need to be basically triggered. Okay, so need what this demo is assuming is that minimal data required is already given, except those that you mentioned that career, etcetera, right? So. Okay, I agree with you. There's a lot of manual data entries missing, but let's assume it's there and the only charges are the default one, right? Yeah, so this after CPM is called and pricing has been called and computation has been called, what the system is currently already doing, if that already happened.

### 说话人 6 · `46:04`

Then you can show, you can see it on your. And charges, right? And I can see this. Okay, can you do one thing? Yeah, can you speak to this process? Okay, maybe if you can have a word with the a party or Rajan or she was, if possible. Okay, as I stated, okay, our correct process is that, okay, this data input, okay, will be okay, auto, right? Based on the S2BNG and the Domain API or okay, data, the OCR data. Alright, yeah, yeah, system will okay, upload. Okay, and the system will do the validation once, okay, the validation is done, then it will look at trigger block 1, basically complete the block 1. In block 1, it will trigger, okay, for this charge API. Okay, right. Not before that. Okay. If there is any exception. 说话人 6 47:09 Okay, it will move the deal into the exception queue. So while moving the deal to exception queue, because it has already crossed, okay, block 1, okay, pricing, okay, API would have already been triggered, right? It will come back, okay, to the maker exception because of some validation failure, right? Once okay, maker is okay, basically doing the modification and the checker is okay validating after that, okay, it will again recompute. Okay, charge API, etc. Block 1, okay, it will again, okay, revalidate. Okay.

### 说话人 1 · `47:53`

That is deep, but soon is in the absence of S2BNG, how do you propose we get to the charging? If I need to show the charging, the data input has to complete first, right? Correct. Okay. Okay. Now, I don't know how to show this, except to say that the Assumption is, let's say, all the data entry is already there.

### 说话人 6 · `48:15`

Then I can take this Assumption right now, okay, that we are already into the maker exception state format, right? That is what, okay, you are. Okay, basically. Okay Trying to to Show Okay I Think that is Okay right Now which Okay Okay then Question。

### 说话人 1 · `48:30`

Let's say charges happen, right? So this is correct already. It's Process Journal. It's that's the place charge type is CHG. But the core banking you already explained, I think these are jail entries that we sent to core banking, but then request journals. I'm confused what it's supposed to be. Here. You say manual entry. So this is user inputs, right? Request journal is user input, which is in 99% case. Okay, nothing. Okay, okay, okay. It is so it is manual intervention majority
