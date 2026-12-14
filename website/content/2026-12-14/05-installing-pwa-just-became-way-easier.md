---
title: '安装 PWA 变得容易多了'
date: 2026-12-14T18:02:17+08:00
draft: false
source: "Hacker News"
originalTitle: 'Making the web a better place to discover and install apps'
originalUrl: "https://blogs.windows.com/msedgedev/2026/12/10/making-the-web-a-better-place-to-discover-and-install-apps/"
hnUrl: ""
points: 
comments: 
---

> The web is a great platform for building, discovering, and using applications. That’s why we’ve been working with the Chromium open-source community to make web app installation simpler and more flexible.

Web 是构建、发现和使用应用程序的绝佳平台。这就是我们一直与 Chromium 开源社区合作，致力于让 Web 应用安装变得更简单、更灵活的原因。

> We’re excited to announce a new feature, available in Microsoft Edge and other Chromium-based browsers today, making it easier for you all to install the web apps you love and giving web developers new ways to reach users: the **Web Install API**.

我们很高兴地宣布一项新功能，该功能今日已在 Microsoft Edge 和其他基于 Chromium 的浏览器中推出，它能让你们更轻松地安装自己喜欢的 Web 应用，并为 Web 开发者提供触达用户的新途径：**Web Install API**。

> ## The web is already full of great apps

## 网络上已经充满了优秀的应用

> Chances are that you already use a lot of different apps in your browser for work, creativity, communication, or entertainment all the time. You might not realize that some of them can also be installed on your device to use them like any other standalone application.

你很有可能已经一直在浏览器中使用很多不同的应用来工作、创作、沟通或娱乐。你可能没有意识到，其中一些也可以安装在你的设备上，像任何其他独立应用程序一样使用。

> Today, however, installing a web app isn’t always obvious. Maybe there’s an installation icon in the browser, or maybe the website offers instructions. Often, however, you might not realize that installing the app is even possible at all. Developers have also had limited control over when and how installation of their own app is offered to you.

然而如今，安装一款 Web 应用并不总是显而易见。浏览器中可能有一个安装图标，或者网站可能会提供安装说明。但很多时候，你甚至可能意识不到这款应用还可以安装。开发人员对何时以及如何向用户提供其自身应用的安装选项，控制权也一直十分有限。

> ## Installing web apps should be simple

## 安装 Web 应用应该很简单

> With the Web Install API, the web apps you already use in Microsoft Edge can now present an installation button directly in their own user interfaces, when and where they see fit. When you click that button, the browser takes over, offering a familiar and trusted installation experience:

借助 Web Install API，你在 Microsoft Edge 中使用的 Web 应用现在可以在其自身用户界面中，在合适的时间和位置直接展示安装按钮。当你点击该按钮时，浏览器将接管安装流程，提供熟悉且值得信赖的安装体验：

![Microsoft Edge installation dialog for the PWAmp music player](https://winblogs.thesourcemediaassets.com/sites/33/2026/12/web-install-pwamp-install-dialog.png)

> Microsoft Edge installation dialog for the PWAmp music player

PWAmp 音乐播放器的 Microsoft Edge 安装对话框

> Try it yourself: [PWAmp, our demo music player](https://microsoftedge.github.io/Demos/pwamp/?about), has an install button built right into its interface.

试试看：[PWAmp，我们的演示音乐播放器](https://microsoftedge.github.io/Demos/pwamp/?about)，其界面中直接内置了一个安装按钮。

> The new installation button makes installing web apps more discoverable and more intuitive.

新的安装按钮让安装 Web 应用变得更加容易发现，也更加直观。

> This doesn’t mean any website can silently install apps on your machine. Microsoft Edge remains in control of the installation flow, and your intent as a user remains central to the experience.

这并不意味着任何网站都可以在你的设备上静默安装应用。Microsoft Edge 仍然主导着安装流程，而你作为用户的意图始终是这一体验的核心。

> ## Bringing app store experiences to the open web

## 将应用商店体验带到开放的 Web

> The Web Install API isn’t limited to web apps installing themselves. It can also be used by store websites to trigger the installation of other web apps.

Web Install API 不仅限于 web 应用自行安装自身。它也可以由商店网站用于触发其他 web 应用的安装。

> In fact, the ability to trigger the installation flow from another site is a key part of the Web Install API, and it gives you a way to both discover and install web apps at the same time. You find a great web app through a curated catalog or a recommendation, and you can then install that web app on your device, right from where you are:

事实上，能够从其他站点触发安装流程是 Web Install API 的一个关键部分，它让你能够同时发现和安装 Web 应用。你可以通过精选目录或推荐发现一款优秀的 Web 应用，然后直接在当前位置将其安装到你的设备上：

![Contoso app store showing web apps and an installation dialog](https://winblogs.thesourcemediaassets.com/sites/33/2026/12/web-install-contoso-app-store.png)

> Contoso app store showing web apps and an installation dialog

Contoso 应用商店显示 Web 应用和安装对话框

> Try it yourself: browse [the Contoso App store demo](https://microsoftedge.github.io/Demos/pwa-store/) and install any of the apps in its catalog, without leaving the page.

亲身体验一下：浏览 [Contoso App store 演示](https://microsoftedge.github.io/Demos/pwa-store/)，无需离开页面即可安装其目录中的任意应用。

> When a web app is installed through the Web Install API, it gets its own icon in the Start menu and taskbar and its own separate window, so it looks and feels like a separate app on your device. However, Microsoft Edge still runs this app behind the scenes, providing you with the privacy and security benefits that underpin the web platform, and respecting any policies your organization has in place.

当 Web 应用通过 Web Install API 安装时，它会在开始菜单和任务栏中拥有自己的图标，并拥有独立的窗口，因此在您的设备上看起来和使用起来都像是一个独立的应用。然而，Microsoft Edge 仍在后台运行该应用，为您提供支撑 Web 平台的隐私和安全保障，并遵循贵组织制定的任何策略。

> ## Guidance for web developers

## Web 开发人员指南

> If you’re a web developer and are excited to start using the Web Install API on your own website, there are two options available to you:

如果你是一名 Web 开发人员，并且迫不及待地想在自己的网站上开始使用 Web Install API，你有以下两个选择：

> - The HTML \<install> element, a browser-provided install button you can just drop in.
> - The navigator.install() browser API, giving you more control over the installation experience.

- HTML \<install> 元素，一个可直接嵌入的、由浏览器提供的安装按钮。
- navigator.install() 浏览器 API，让你对安装体验拥有更多控制力。

> The HTML \<install> element gives you a simple declarative way to get started while providing users with a browser-managed button they can quickly recognize. To install your own app, just drop the element in your HTML page:

HTML \<install> 元素为你提供了一种简单的声明式入门方式，同时为用户提供了一个由浏览器管理的按钮，用户可以快速识别它。要安装你自己的应用，只需将该元素放入你的 HTML 页面：

```
<install></install>
```

> And to install a cross-origin app, just point to its manifest. You can even add fallback content that links to the app instead if the browser doesn’t support the install element yet:

要安装跨源应用，只需指向其 manifest 即可。如果浏览器尚不支持 install 元素，你甚至可以添加回退内容，改为直接链接到该应用：

```
<install manifest="https://example.com/manifest.webmanifest">
  <a href="https://example.com/">Launch Awesome App</a>
</install>
```

> It’s a great option that requires very few code changes to your existing app and gives your users a highly trusted way to install either your own app or third-party apps.

这是一个很好的选择，只需对现有应用进行极少的代码更改，就能为用户提供一种高度可信的方式来安装您自己的应用或第三方应用。

> The browser is responsible for the general appearance of the button and its content, but you can still customize the button to match your app’s look and feel if you want:

浏览器负责按钮及其内容的整体外观，但你仍可根据需要自定义按钮，使其与你 app 的整体外观和风格相匹配：

![Two examples of customized Install buttons](https://winblogs.thesourcemediaassets.com/sites/33/2026/12/web-install-button-styles.png)

> Two examples of customized Install buttons

两个自定义 Install 按钮示例

> To learn more, check out our [usage instructions and demo](https://github.com/MicrosoftEdge/Demos/blob/main/pwa-install-element/README.md) and [MDN for the full documentation](https://developer.mozilla.org/docs/Web/HTML/Reference/Elements/install).

如需了解更多信息，请查看我们的[使用说明和演示](https://github.com/MicrosoftEdge/Demos/blob/main/pwa-install-element/README.md)和 [MDN 完整文档](https://developer.mozilla.org/docs/Web/HTML/Reference/Elements/install)。

> If you need more control, for example by creating your own installation UI using HTML and CSS, use the navigator.install() browser API. This API lets you write your own HTML, CSS, and JavaScript code to design the installation experience, giving you full control over the UI. It’s more work, but it’s also a lot more flexible and can therefore adapt to more use cases.

如果你需要更强的控制力，例如使用 HTML 和 CSS 创建你自己的安装 UI，那么请使用 navigator.install() 浏览器 API。该 API 让你能够编写自己的 HTML、CSS 和 JavaScript 代码来设计安装体验，从而完全掌控 UI。虽然工作量更大，但它的灵活性也高得多，因此可以适用于更多使用场景。

> However, because you design the installation experience yourself, installing apps via the navigator.install() API is subject to user permission, while the \<install> button isn’t.

然而，由于安装体验由你自行设计，通过 navigator.install() API 安装应用时需要获得用户许可，而 \<install> 按钮则不需要。

> To install your own app:

安装你自己的应用：

```
const button = document.querySelector('#install');
button.addEventListener('click', async () => {
  try {
    await navigator.install();
  } catch (error) {
    if (error.name === 'DataError') {
      // Invalid install data.
    } else if (error.name === 'AbortError') {
      // The user cancelled, or the browser rejected the installation.
    }
  }
});
```

> To install a third-party app instead, pass the app manifest URL and, optionally, its manifest ID, to the install method:

若要改为安装第三方 app，请将 app manifest URL 以及可选的 manifest ID 传递给 install 方法：

```
await navigator.install({
  manifest: 'https://example.com/manifest.webmanifest',
  manifestId: 'https://example.com/?source=pwa'
});
```

> To learn more, see our [usage instructions and demo](https://github.com/MicrosoftEdge/Demos/blob/main/pwa-install-api/README.md), and [MDN for the full documentation](https://developer.mozilla.org/docs/Web/API/Navigator/install).

如需了解更多，请查看我们的[使用说明和演示](https://github.com/MicrosoftEdge/Demos/blob/main/pwa-install-api/README.md)，以及 [MDN 完整文档](https://developer.mozilla.org/docs/Web/API/Navigator/install)。

> Oh, and if you’re using [GitHub Copilot CLI](https://github.com/github/copilot-cli) or another AI-powered coding assistant, you can also get all the support you need to use the Web Install API by installing [Modern Web Guidance](https://developer.chrome.com/docs/modern-web-guidance), a set of AI coding skills we’re developing in collaboration with Google that includes guidance for web app installation.

哦，另外，如果您正在使用 [GitHub Copilot CLI](https://github.com/github/copilot-cli) 或其他 AI 驱动的编程助手，您还可以通过安装 [Modern Web Guidance](https://developer.chrome.com/docs/modern-web-guidance) 来获得使用 Web Install API 所需的所有支持，这是一套我们正在与 Google 合作开发的 AI 编程技能，其中包含 Web 应用安装的指导。

> The Microsoft Edge team has collaborated with the Chrome team to implement the API in Chromium. It is now available by default in Edge and Chrome version 158 and later (or other Chromium-based browsers with matching versions), on Windows, macOS, Linux, and ChromeOS.

Microsoft Edge 团队已与 Chrome 团队合作，在 Chromium 中实现了该 API。现在，它已在 Windows、macOS、Linux 和 ChromeOS 上的 Edge 和 Chrome 158 及更高版本中默认可用（或其他匹配版本的基于 Chromium 的浏览器）。

> If you manage Microsoft Edge in your organization, your existing web app policies still apply. For example, the [WebAppInstallByUserEnabled](https://learn.microsoft.com/deployedge/microsoft-edge-policies/webappinstallbyuserenabled) policy lets you turn off user-initiated web app installation entirely.

如果您在组织中管理 Microsoft Edge，您现有的 Web 应用策略仍然适用。例如，[WebAppInstallByUserEnabled](https://learn.microsoft.com/deployedge/microsoft-edge-policies/webappinstallbyuserenabled) 策略可以完全关闭用户发起的 Web 应用安装。

> ## Discover and install your favorite apps

## 发现并安装你喜欢的应用

> The web makes it very easy to discover and to share content. And now, with the Web Install API in Microsoft Edge and other Chromium-based browsers, we’re making it easier to install apps too.

Web 让发现和分享内容变得非常容易。现在，借助 Microsoft Edge 和其他基于 Chromium 的浏览器中的 Web Install API，我们也让安装应用变得更加容易。

> So, be on the lookout for new install experiences on your favorite web apps and, if you’re a web developer, try the Web Install API and let us know what you think.

因此，请留意你最喜欢的 Web 应用上新的安装体验，如果你是一名 Web 开发者，请尝试 Web Install API，并告诉我们你的看法。
