---
title: Use video as a background in your Next.js project
description: Learn how to use video as a background in your Next.js project with optimal performance
date: 2026-02-07
type: guide
authors: [imsingh]
tags:
  - nextjs
  - JavaScript
  - blog
  - video
  - imagekit
---

## Overview

A video background might look great during development, but it often causes performance issues when your Next.js app reaches real users and networks.

This article shows you how to use a video optimization service like ImageKit to automatically compress videos and serve the correct format for each device and operating system.

For a working example, see the [GitHub repository](https://github.com/imsingh/nextjs-background).

## Introduction

Background videos are commonly used in hero sections to add visual interest and motion without requiring user interaction.

Unlike regular videos, background videos are typically:

- Autoplayed
- Muted
- Looped
- Treated as decorative elements rather than core content

Because they start automatically and often sit behind critical UI, background videos need to load fast and stay out of the way. When you implement it correctly, users will focus on the atmosphere it creates.

### The problem with background videos

The biggest challenge with background videos is the cost of running them on users' devices.

During development, you'll likely have a fast machine with a good internet connection. However, in production, you can't control that.

Your users might be dealing with:

- Low-end mobile devices
- Unstable connections
- Browsers that don't support your video format

In this article, you'll create an example Next.js application with a background video and learn how to optimize it.

## Prerequisites

Before you start, make sure you have:

- **A video to use as background**: We'll use [this ocean video](https://www.pexels.com/video/the-ocean-is-dark-and-rough-with-waves-7513671/) from Pexels
- **Free ImageKit account**: Sign up at [imagekit.io/registration](https://imagekit.io/registration/)
- **Development environment** with [Node.js](https://nodejs.org/en/download) installed

## Set up the project

Let's start by scaffolding your Next.js app.

In your terminal, run the following commands:

```bash
npx create-next-app@latest nextjs-background
```

When prompted with **Would you like to use the recommended Next.js defaults?**, select **Yes, use recommended defaults**.

The default settings include ESLint and Tailwind CSS. The CLI will start installing all required dependencies.

After the CLI installs the dependencies, run the following command in your terminal:

```bash
cd nextjs-background
npm run dev
```

The command starts a dev server at `http://localhost:3000`.

## Add video to the project

Now let's add the video file:

1. Open this project in your favorite IDE.
2. Download the [Pexels video](https://videos.pexels.com/video-files/7513671/7513671-uhd_2560_1440_24fps.mp4).
3. Place it in the `public` directory in your project.
4. Rename the file to `bg-video.mp4`.

You'll use this video as the background.

## Create a page with a background video

Update the file `app/page.tsx` with the following content:

```tsx
import Link from 'next/link';

export default function Home() {
  return (
    <div className="relative w-full h-screen overflow-hidden">
      <video
        autoPlay
        muted
        loop
        playsInline
        className="absolute inset-0 w-full h-full object-cover"
      >
        <source src="/bg-video.mp4" type="video/mp4" />
        Your browser does not support the video tag.
      </video>

      <div className="absolute inset-0 bg-black/40">
        <div className="relative z-10 flex flex-col items-center justify-center h-full text-center text-white space-y-6 px-4">
          <h1 className="text-5xl md:text-7xl font-bold tracking-tight">
            Welcome to Our Site
          </h1>
          <p className="text-xl md:text-2xl max-w-2xl text-gray-200">
            Experience stunning visuals with our video background hero section
          </p>
          <Link
            href="/imagekit"
            className="bg-white text-black px-6 py-3 rounded-lg font-semibold hover:bg-gray-200 transition-colors"
          >
            Visit ImageKit version
          </Link>
        </div>
      </div>
    </div>
  );
}
```

If you open the browser, you'll see the following UI:

![Non-ImageKit demo page](./assets/img/non-imagekit-screenshot.png)

### Understand the code

Let's break down what's happening here.

The default Next.js app uses `app/page.tsx` for the landing page. The code on the landing page includes:

- A root `div` element that has the background video
- Some overlaid content in front of the video
- A link to the not-yet-created ImageKit version page at `/imagekit`

For the video, we're using the following attributes:

- `autoPlay`: The video plays automatically when the page loads. It is essential for background videos.
- `muted`: Required for autoplay to work on most mobile browsers.
- `loop`: Video repeats continuously.
- `playsInline`: Prevents fullscreen playback on iOS (essential for backgrounds).

:::note
To understand how routing works in Next.js, see [Pages and Layouts](https://nextjs.org/docs/pages/building-your-application/routing/pages-and-layouts).
:::

### Check performance

Now let's see what you're actually serving to users.

To check performance:

1. Open your browser's developer tools (F12 or right-click > **Inspect**).
2. Select the **Network** tab.
3. Refresh the page and observe what happens.

#### Performance issues

You'll notice that the `bg-video.mp4` file is massive—the Pexels video we downloaded is around 30 MB. That's a huge download, particularly for users on mobile devices or slower connections.

Also, every browser and device will download the same-sized video, which isn't ideal.

:::note
Most CDNs do some optimization by default, such as sending partial content. Therefore, you'll see **Status Code: 206 Partial Content** in the Network tab for the background video.
:::

If you check the **Timing** tab, you'll also see that the browser spent most of the time downloading the video.

##### Web vitals metrics

Also, when you get the web vitals for this page in Lighthouse, you'll see metrics similar to the following:

- FCP (First Contentful Paint): ~1.2s
- LCP (Largest Contentful Paint): ~2.3s

![Non-ImageKit stats](./assets/img/non-imagekit-stats.jpg)

:::note
To learn about FCP and LCP, visit [Web vitals](https://web.dev/articles/vitals).
:::

## ImageKit version

Let's rebuild the page using ImageKit and see the difference.

### Upload your video to ImageKit

Follow these steps to upload your video:

1. Sign in to your ImageKit account and go to `https://imagekit.io/dashboard/`.
2. From the side menu, open **Media library**.
3. Select **+New**.
4. Select **File upload** from the dropdown menu.
5. Upload the `bg-video.mp4` file from your public directory.

Your video will be available at:

```
https://ik.imagekit.io/your_imagekit_id/bg-video.mp4
```

:::Note
Replace `your_imagekit_id` with your actual ImageKit ID in URLs and in the following code. To find it, see your [Profile section](https://imagekit.io/dashboard/profile).
:::

### Use the video in your Next.js app

Create a new file at `app/imagekit/page.tsx` with the following content:

```tsx
import Link from 'next/link';

export default function ImageKitPage() {
  return (
    <div className="relative w-full h-screen overflow-hidden">
      <video
        autoPlay
        muted
        loop
        playsInline
        className="absolute inset-0 w-full h-full object-cover"
      >
        <source
          src="https://ik.imagekit.io/your_imagekit_id/bg-video.mp4"
          type="video/mp4"
        />
        Your browser does not support the video tag.
      </video>

      <div className="absolute inset-0 bg-black/40">
        <div className="relative z-10 flex flex-col items-center justify-center h-full text-center text-white space-y-6 px-4">
          <h1 className="text-5xl md:text-7xl font-bold tracking-tight">
            Welcome to Our Site
          </h1>
          <p className="text-xl md:text-2xl max-w-2xl text-gray-200">
            Experience stunning visuals with our video background hero section
          </p>
          <Link
            href="/"
            className="bg-white text-black px-6 py-3 rounded-lg font-semibold hover:bg-gray-200 transition-colors"
          >
            Visit Non-ImageKit version
          </Link>
        </div>
      </div>
    </div>
  );
}
```

:::tip
In a real-world app, instead of hard-coding your ImageKit ID, use environment variables. For more information, see the [Environment Variables](https://nextjs.org/docs/pages/guides/environment-variables) guide in Next.js.
:::

### What changed

The key differences from the original implementation:

- Using ImageKit-delivered video URLs
- ImageKit handles compression, correct format, and optimization automatically

You'll see a new page at `/imagekit` with the optimized version.

### Compare the performance

The results show significant improvements:

| Metric                         | Before | After    | Improvement     |
| ------------------------------ | ------ | -------- | --------------- |
| Video size                     | ~30 MB | ~23.5 MB | 21.7% reduction |
| FCP (First Contentful Paint)   | ~1.2s  | ~0.9s    | 25% faster      |
| LCP (Largest Contentful Paint) | ~2.3s  | ~1.3s    | 43% faster      |

:::note
The "After" measurements reflect VP9/WebM format served by ImageKit CDN with quality setting 50, while "Before" is H.264/MP4 from local server. The improvement comes from both compression and format conversion.
:::

![ImageKit stats](./assets/img/imagekit-stats.jpg)

## What ImageKit does under the hood

You might be wondering how ImageKit reduces the file size while maintaining quality. Let's look behind the scenes.

### Automatic video compression

ImageKit automatically compresses videos to reduce the file size without compromising visual quality.

ImageKit measures video quality on a scale of 1 to 100, with 1 being the lowest and 100 the best. The default quality is 50, but you can change it in the Imagekit dashboard.

### Automatic format conversion

Our original video is in MP4 format. However, if you open the Network tab in Chrome in Windows and check **Content-Type** header, you'll see the value `video/webm`, which is a modern and more performant format.

ImageKit also automatically converts your videos to different formats by detecting browser's capabilities and serving the better format when supported. Even when the URL ends in `.mp4`.

For more information about supported formats, see [Transformation](https://imagekit.io/docs/transformations#supported-formats).

:::tip

ImageKit can also do other optimizations, like resizing the video or removing the video or audio.

To learn more, see [Video Optimizations](https://imagekit.io/docs/video-optimization#limits-and-supported-video-formats).
:::

## Best practices

Here are some of the tips that can help you.

### Use a fallback image

Videos can fail to load for many reasons:

- Slow connection
- Browser issues
- Codec problems
- User settings

Always offer a fallback image using the `poster` attribute. In fact, ImageKit can automatically generate a thumbnail from your video. Just add `/ik-thumbnail.jpg` to the video URL as following:

```tsx
<video poster="https://ik.imagekit.io/your_imagekit_id/bg-video.mp4/ik-thumbnail.jpg">
  <source
    src="https://ik.imagekit.io/your_imagekit_id/bg-video.mp4"
    type="video/mp4"
  />
</video>
```

The poster image is shown while the video loads, giving users something to look at instead of a blank screen.

### Respect reduced motion preferences

#### Why this matters

Some users have good reasons to avoid background videos.

People with vestibular disorders, migraines, or motion sensitivity can find autoplay videos physically uncomfortable or even nauseating.

Most operating systems let users indicate a preference for reduced motion. You can check this with the `prefers-reduced-motion` media query.

#### Implementation

```tsx
'use client';

import { useEffect, useState } from 'react';
import Image from 'next/image';

export default function AccessibleVideoBackground() {
  const [prefersReducedMotion, setPrefersReducedMotion] = useState(false);

  useEffect(() => {
    // Check initial preference
    const mediaQuery = window.matchMedia('(prefers-reduced-motion: reduce)');
    setPrefersReducedMotion(mediaQuery.matches);

    // Listen for changes
    const handleChange = (e: MediaQueryListEvent) => {
      setPrefersReducedMotion(e.matches);
    };

    mediaQuery.addEventListener('change', handleChange);
    return () => mediaQuery.removeEventListener('change', handleChange);
  }, []);

  return (
    <div className="relative w-full h-screen overflow-hidden">
      {prefersReducedMotion ? (
        <Image
          src="https://ik.imagekit.io/your_imagekit_id/bg-video.mp4/ik-thumbnail.jpg"
          alt="Ocean waves background"
          fill
          className="object-cover"
          priority
        />
      ) : (
        <video
          autoPlay
          muted
          loop
          playsInline
          className="absolute inset-0 w-full h-full object-cover"
        >
          <source
            src="https://ik.imagekit.io/your_imagekit_id/bg-video.mp4"
            type="video/mp4"
          />
        </video>
      )}
    </div>
  );
}
```

This simple check can make your site accessible to thousands more people. It's a small code change that makes a big difference.

## Summary

Background videos can look great but require careful handling to avoid performance pitfalls, especially on mobile devices and slower networks.

### Why use ImageKit

The benefit of using a service like ImageKit is that you get all these optimizations without becoming a video encoding expert.

Upload once, and ImageKit handles the rest:

- Automatic compression
- Format conversion
- CDN delivery
- Thumbnail generation

### Next steps

Want to see the complete code?

Check out the [GitHub repository](https://github.com/imsingh/nextjs-background) and adapt it for your own projects.

#### Try this experiment

You can run the example project and do the following experiment:

1. In developer tools, select the **Network** tab.
2. Open the throttling dropdown.
3. Select **Slow 4G**.
4. Refresh the page.

Compare the original and the ImageKit version and see the performance difference. Let us know in the comments section below about your findings.

Happy coding!

## Related resources

- [ImageKit Video Optimization Guide](https://docs.imagekit.io/features/video-optimization): Deep dive into ImageKit's video features
- [MDN: The Video Element](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/video): Complete reference for HTML video
- [MDN: prefers-reduced-motion](https://developer.mozilla.org/en-US/docs/Web/CSS/@media/prefers-reduced-motion): Accessibility media query reference
