This is a [Next.js](https://nextjs.org) project bootstrapped with [`create-next-app`](https://nextjs.org/docs/app/api-reference/cli/create-next-app).

A Next.js project with two versions - one using local video and one using ImageKit CDN.

## Getting Started

### 1. Install Dependencies

```bash
npm install
```

### 2. Configure Environment Variables

Create a `.env.local` file in the root directory with:

```
NEXT_PUBLIC_IMAGEKIT_ID=your_imagekit_id
```

Replace `your_imagekit_id` with your actual ImageKit ID.

### 3. Run the Development Server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

## Pages

- **Homepage** - `/` - Uses local video file
- **ImageKit Version** - `/imagekit` - Uses ImageKit CDN with your configured ID

## Environment Variables

| Variable                  | Required | Description              |
| ------------------------- | -------- | ------------------------ |
| `NEXT_PUBLIC_IMAGEKIT_ID` | Yes      | Your ImageKit account ID |
