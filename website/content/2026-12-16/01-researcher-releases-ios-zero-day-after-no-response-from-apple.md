---
title: '研究者在苹果未作出回应的情况下发布了iOS零日漏洞。'
date: 2026-12-16T17:30:29+08:00
draft: false
source: "Hacker News"
originalTitle: 'lostfnm/hotd0g'
originalUrl: "https://github.com/lostfnm/hotd0g"
hnUrl: ""
points: 
comments: 
---

> ## hotd0g

## hotd0g

> ## TLDR

## TLDR

本文简要概述了论文的主要贡献和发现。

> Hotd0g is a sandbox escape for iOS 15.0 to 27.3 (RC). (Note: as of writing, Hotd0g is a 0 day. This section will be updated once it is finally fixed.)

Hotd0g 是一个适用于 iOS 15.0 至 17.3 (RC) 的沙盒逃逸漏洞。（注：撰写本文时，Hotd0g 仍是一个 0 day 漏洞。一旦该漏洞最终得到修复，本节将进行更新。）

> Hotd0g can read and write the following roots and anything mobile owned under them (excluding Keychain, TCC and live Health):

Hotd0g 可以读取和写入以下根 以及它们下属的任何移动内容（ 除 Keychain、 TCC 和 live Health 外 ：

> - `/private/var/mobile/Containers`
> - `/private/var/mobile/Media`
> - `/private/var/mobile/Library`

- /private/var/mobile/Containers
- /private/var/mobile/Media
- /private/var/mobile/Library

> `siriactionsd` coordinates running and syncing of shortcuts created in the Shortcuts application, among other Shortcuts-related auxiliary tasks. It runs as `mobile` but has a bunch of sandbox exceptions and exposes an XPC interface. It looked interesting enough so I decided to spend some of my time and tokens on it.

`siriactionsd` 协调在 Shortcuts 应用中创建的捷径的运行和同步，以及其他与 Shortcuts 相关的辅助任务。它以 `mobile` 身份运行，但拥有一大批沙盒例外，并暴露了一个 XPC 接口。它看起来足够有趣，因此我决定花一些时间和 token 在它上面。

> In the following I'll describe what I found while exploring VoiceShortcuts and how I managed to chain it with another bug in `PhotosFileProvider` to largely improve its impact.

在下面 I'll describe what I found while exploring VoiceShortcuts and how I managed to chain it with another bug in `PhotosFileProvider` to largely improve its impact.

> ## Background

## 背景

> As you should know processes can mint a sandbox extension which it then consumes to access one specific path/file that's not available otherwise. One of the ways you can actually get one of these extensions is by resolving a bookmark. You give iOS a bookmark, it figures out what it points to and returns a URL with the sandbox extension.

你应该知道，进程可以生成一个沙箱扩展，然后它会使用该扩展来访问一个特定的路径/文件，而在其他情况下无法访问。一种获取这些扩展的方法是通过解析一个书签。当你给 iOS 一个书签时，它推断出它所指向的内容，并返回包含沙箱扩展的 URL。

> A bookmark (`NSURL` bookmark data) is a table of records. What actually matters for us is the FileProvider identifier:

书签（`NSURL` 书签数据）是一张记录表。对我们来说，真正重要的是 FileProvider 标识符：

```
fp:/<blob>/<provider>/<domain>/<item>
fp:/<base64 HMAC>/com.apple.CloudDocs.iCloudDriveFileProvider/<domain UUID>/__fp/fs/fileID(58147)
```

> `<blob>` is Apple's integrity check on the identifier, a per-app HMAC-SHA256 over the provider/domain/item. This surely works as intended...

<blob> 是 Apple 的完整性检查 identifier，一个每应用的 HMAC-SHA256 覆盖 provider/domain/item。这果然按预期工作。

> `<provider>` tells iOS what FileProvider owns that file.

`<provider>` 告诉 iOS 哪个 FileProvider 拥有该文件。

> `<domain>` this field lets us pick which domain we want because a provider can serve more than one.

<domain> 此字段允许我们选择想要的域，因为提供商可以服务多个。

> `<item>` is the file we actually want resolved and will become more interesting once we point it to where we want it:p

`<item>` 是我们实际上希望被解析的文件，一旦我们将它指向目标位置，它将变得更有意义。

> ## The bug

## 这个 bug

> So how do we get something to resolve one of these for us? Back to `siriactionsd`.

那么，我们该如何才能让某东西来解决其中一个？回到 `siriactionsd`。

> `siriactionsd` vends the mach service `com.apple.siri.VoiceShortcuts.xpc` which exports the `VCVoiceShortcutManagerXPCInterface` with around 70 methods. Particularly interesting is `-[VCVoiceShortcutManagerAccessWrapper resolveBookmarkData:completion:]` which takes bookmark data from the caller, resolves it and returns an `FPSandboxingURLWrapper`.

`siriactionsd` 提供 mach 服务 `com.apple.siri.VoiceShortcuts.xpc`，该服务导出 `VCVoiceShortcutManagerXPCInterface`，接口包含约 70 个方法。值得关注的 `-[VCVoiceShortcutManagerAccessWrapper resolveBookmarkData:completion:]` 方法从调用方获取 bookmark data，解析它并返回 `FPSandboxingURLWrapper`。

```
- (void)resolveBookmarkData:(NSData *)bookmarkData
                 completion:(void (^)(FPSandboxingURLWrapper *, NSError *))completion
{
    NSError *error = nil;
    BOOL stale = NO;
    NSURL *url = [NSURL URLByResolvingBookmarkData:bookmarkData
                                           options:0
                                     relativeToURL:nil
                               bookmarkDataIsStale:&stale
                                             error:&error];
    if (!url) { completion(nil, error); return; }

> [url startAccessingSecurityScopedResource];
>     NSFileCoordinator *coordinator = [NSFileCoordinator new];
>     [coordinator coordinateReadingItemAtURL:url options:0 error:&error byAccessor:^(NSURL *u) {
>         BOOL writable = [u wf_fileIsWritable];
>         FPSandboxingURLWrapper *wrapper =
>             [FPSandboxingURLWrapper wrapperWithURL:u readonly:!writable error:&error];
>         completion(wrapper, error);
>     }];
> }
> ```

```objective-c
[url startAccessingSecurityScopedResource];
NSFileCoordinator *coordinator = [NSFileCoordinator new];
[coordinator coordinateReadingItemAtURL:url options:0 error:&error byAccessor:^(NSURL *u) {
    BOOL writable = [u wf_fileIsWritable];
    FPSandboxingURLWrapper *wrapper =
        [FPSandboxingURLWrapper wrapperWithURL:u readonly:!writable error:&error];
    completion(wrapper, error);
}];
```

> Interestingly enough this method does not utilize the check that is used for all the other ones, the VCAccessSpecifier, whose allowFileBookmarksAccess property decides whether the calling app is allowed to resolve file bookmarks at all.

值得注意的是，该方法未使用其他所有方法中通用的检查， VCAccessSpecifier 的 allowFileBookmarksAccess 属性决定调用应用是否被允许解析文件书签。

> Here is a comparison of the vulnerable `VCVoiceShortcutManagerAccessWrapper resolveBookmarkData:completion:` and the very similar but properly gated `resolveFilePath:workflowID:completion:`.

这是一份关于 `VCVoiceShortcutManagerAccessWrapper resolveBookmarkData:completion:` 的漏洞比较，以及与类似但已正确门控的 `resolveFilePath:workflowID:completion:` 的对比。

```
- (void)resolveFilePath:(NSString *)path
             workflowID:(NSString *)workflowID
             completion:(void (^)(FPSandboxingURLWrapper *, NSError *))completion
{
    if (![self.accessSpecifier allowFileBookmarksAccess]) {
        completion(nil, [NSError vc_voiceShortcutErrorWithCode:1011 reason:@"Access was denied"]);
        return;
    }

> NSError *error = nil;
>     NSData *bookmark = [[WFDatabase defaultDatabase]
>                           bookmarkDataForWorkflowID:workflowID
>                                                path:[path stringByStandardizingPath]
>                                               error:&error];
>     if (!bookmark) { completion(nil, error); return; }

```objc
NSError *error = nil;
NSData *bookmark = [[WFDatabase defaultDatabase]
                      bookmarkDataForWorkflowID:workflowID
                           path:[path stringByStandardizingPath]
                              error:&error];
if (!bookmark) { completion(nil, error); return; }
```

> BOOL stale = NO;
>     NSURL *url = [NSURL URLByResolvingBookmarkData:bookmark.bookmarkData
>                                            options:0
>                                      relativeToURL:nil
>                                bookmarkDataIsStale:&stale
>                                              error:&error];
>     if (!url) { completion(nil, error); return; }

```objectivec
BOOL stale = NO;
NSURL *url = [NSURL URLByResolvingBookmarkData:bookmark.bookmarkData
                                           options:0
                                     relativeToURL:nil
                               bookmarkDataIsStale:&stale
                                             error:&error];
if (!url) { completion(nil, error); return; }
```

> [url startAccessingSecurityScopedResource];
>     NSFileCoordinator *coordinator = [NSFileCoordinator new];
>     [coordinator coordinateReadingItemAtURL:url options:0 error:&error byAccessor:^(NSURL *u) {
>         BOOL writable = [u wf_fileIsWritable];
>         FPSandboxingURLWrapper *wrapper =
>             [FPSandboxingURLWrapper wrapperWithURL:u readonly:!writable error:&error];
>         completion(wrapper, error);
>     }];
> }
> ```

 [url startAccessingSecurityScopedResource];
    NSFileCoordinator *coordinator = [NSFileCoordinator new];
    [coordinator coordinateReadingItemAtURL:url options:0 error:&error byAccessor:^(NSURL *u) {
        BOOL writable = [u wf_fileIsWritable];
        FPSandboxingURLWrapper *wrapper =
            [FPSandboxingURLWrapper wrapperWithURL:u readonly:!writable error:&error];
        completion(wrapper, error);
    }];
}

> It differs in two ways, it looks up the bookmark in `WFDatabase` by `workflowID` instead of taking it from the caller and it checks `allowFileBookmarksAccess` first and returns an error when the caller isn't allowed.

它有两点不同，它通过 `workflowID` 在 `WFDatabase` 中查找书签，而不是从调用者那里获取，并且它首先检查 `allowFileBookmarksAccess`，当调用者没有允许时返回错误。

> It looks like Apple just forgot to add the check LOL.

看起来 Apple 只是忘记加了检查 LOL。

> On top of that `siriactionsd` also resolves the blob on a path that never actually checks it, so we can keep a real blob, swap the provider and item to anything, and it will still resolve.

此外，`siriactionsd` 还会解析一个从未被检查过的路径上的 blob，因此我们可以保留真实的 blob，并交换 provider 和 item 到任何地方，它仍然能解析。

> ## Escalation

## 升级

> The obvious first target were iCloud containers but I wanted more impact and the ability to read the apps real data and not just iCloud data containers.

显然的首要目标是 iCloud 容器，但我希望产生更大影响，并能读取应用的真实数据，而不仅仅是 iCloud 数据容器。

> This is where `PhotosFileProvider` comes into the equation, it is vulnerable to a path traversal out of its own tree into `/private/var/mobile/Containers` and `/private/var/mobile/Media`. The only thing that actually limits us here are its own sandbox grants. So by changing the provider to `PhotosFileProvider` and setting the item to `<item> = ../../../../Data/Application` we now have read and write to the containers of other apps!

在这里 `PhotosFileProvider` 起关键作用，它存在 path traversal 漏洞，可越过自身树界限访问 `/private/var/mobile/Containers` 和 `/private/var/mobile/Media`。唯一限制我们的因素仅是其自身的沙盒权限。因此，将提供者更改为 `PhotosFileProvider`，并将项目设置为 `<item> = ../../../../Data/Application`，即可对其他应用的容器进行读写操作！

> The same forge also works with `LocalStorage`. We can hand it an item like `fid=<inode>` and it resolves the inode and returns the file. For this we use `fsgetpath`, it turns an inode into its real path and back, so we can now also access `/private/var/mobile/Library`.

同样的 forge 也与 `LocalStorage` 一起工作。我们可以把 `fid=<inode>` 这样的项交给它，它会解析 inode 并返回文件。为此，我们使用 `fsgetpath`，它将 inode 转换为其真实路径并返回，这样我们现在也可以访问 `/private/var/mobile/Library`。

> I could not figure out if the impact here can be further improved. Feel free to let me know on Discord @lostfnm or submit a PR:)

我无法判断这里的影响是否还能进一步提升。欢迎在 Discord @lostfnm 上告知或提交 PR:)

> ## Notes to Apple

## 致 Apple 的说明

> I really didn't want to drop this as a 0 day. I know the risks that come with releasing it before it is fixed, but your actions force me to do it.

我真的不想把这当作 0 day 发布。我知道在它修复之前发布它带来的风险，但你的行为迫使我这么做。

> I found and reported this vulnerability on 24/07/2026, that's FIVE months ago! Since then it looks like nothing has happened, the report hasn't moved and the Fall 2026 fix estimate just disappeared one day.

我在 24/07/2026 发现并报告了这个漏洞，那已经是 FIVE 个月前了！自那以后，看起来什么都没有发生，报告一直没有进展，Fall 2026 的修复预估一天突然消失了。

> I have not shared this exploit with anyone, yet at least two different people also have it in hand. I wanted to just get a bounty and go down the good path, but I cannot do that anymore. I know that I will not receive a payout if anyone releases this publicly before it's patched, and I will also get no recognition if I am not first to release it.

我还没有与任何人分享这个漏洞，但至少有两个不同的人也掌握着它。我只想通过领取赏金并走上正确的道路，但我已经做不到这一点了。我知道，如果有人在修复之前将其公开，我将不会收到任何支付，而且如果我不是第一个公开它，我也得不到任何认可。

> If your system would still award researchers who reported issues first, instead of screwing all of us over, I wouldn't be forced to drop it as a 0 day.

如果你们的系统仍然奖励最先报告问题的研究人员，而不是坑害所有用户，我就不被迫把它当作 0 day 公开披露了。
