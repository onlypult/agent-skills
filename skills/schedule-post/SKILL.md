---
name: schedule-post
description: Create, schedule, publish or draft a social media post in Onlypult. Use when the user wants to post something, schedule it for a time, save a draft, publish now, edit or delete a scheduled post, or asks whether a publishing option exists (AI label, poll, pin, buttons, spoiler, silent, offer, Story, Reels, first comment, auto-delete).
---

# Schedule a post

Turn the user's request into one Onlypult post, in the right mode, on the right profiles.

## Steps

1. **Get the account context.** Call `account_get`. It returns `timezone`, `plan_end_at` and `publish_at_format`. Times the user gives are in that timezone unless they say otherwise.
2. **Pick the profiles.** Call `profiles_list`. Match the user's words ("my Instagram", "the company LinkedIn") to profile `id`s. If two profiles share a platform, or the match is unclear, ask which one. Never guess between accounts.
   If the user asks what networks are supported, call `profiles_platforms_list`.
3. **Check limits when the text is long or has media.** Call `posts_limits` with a `profile_id` and compare text length and media count. This is cheaper than finding out from a 422 error.
4. **Choose the mode from what the user said:**
   - "draft", "save for later", "don't publish" → `posts_create` with `is_draft: true`
   - "now", "immediately" → `posts_publish_now`
   - a date or time → `posts_create` with `publish_at`
5. **Format the time.** `publish_at` is always `"Y-m-d H:i"` in the account timezone, for example `"2026-07-07 14:00"`. Convert "tomorrow at 2pm" yourself using today's date. It must be in the future and not later than `plan_end_at`.
6. **Add media if there is any.** See the `upload-media` skill. A public image or video URL goes in `media_urls` (up to 10).
7. **Create the post, then confirm.** Tell the user the profiles, the local time it goes out, and the post id. Offer `posts_get` if they want to check it.

## If they ask whether something is possible

Answer from this list. Do not say a listed option is unsupported. Put per-platform settings in `platform_options.{platform}`, never as top-level fields; put generic post flags in top-level `post_options`. An unknown key, an unknown field, or a field on the wrong platform returns HTTP 400 and is not applied — tell the user, do not claim it was set.

`profiles_list` platform `instagram_business` (Facebook or Instagram Login) uses the `instagram` key. A legacy platform value `instagram` cannot set `is_ai_generated`.

- AI label (AI info, Made with AI, AI disclosure): `platform_options.{platform}.is_ai_generated` on `instagram` (Graph `instagram_business`), `facebook` (Page Reels with `is_reels: true`), `threads`, `tiktok` (Direct Post), `youtube`, and `twitter`. Rejected everywhere else.
- Story: `is_story` on `instagram`, `facebook`, `vkontakte`, `telegram` (MTProto user or channel). See the `short-form-video` skill.
- Reel, trial Reel and share to feed: `is_reels` on `instagram` and `facebook`; `graduation_strategy` (`MANUAL` or `SS_PERFORMANCE`) and `share_to_feed` on `instagram` only.
- Hide likes / counts: `instagram.hide_counts` (Instagram Personal feed), `youtube.hide_likes`.
- YouTube Short & metadata: `is_shorts`, `privacy` (`public` | `unlisted` | `private`), `category` (`profiles_get_youtube_categories`), `is_made_for_kids`, `license` (`youtube` | `creativeCommon`), `tags`, `title` (required).
- TikTok: `privacy`, `disable_comment`, `disable_duet`, `disable_stitch`, `has_commercial_content`, `has_own_commercial_content`, `has_third_party_commercial_content`, `auto_add_music`.
- Comments off: `disable_comment` on `instagram`, `tiktok`, `vkontakte`.
- Pin & inline URL buttons: `pin_message` and `buttons` (`[{title, url}]`, up to 5 on `telegram`, up to 3 on `max`).
- Native poll: `platform_options.{telegram,vkontakte,threads,twitter,linkedin,odnoklassniki}.poll` (top-level `poll` is a shortcut for `telegram` and `vkontakte` only).
- Links & boards: `pinterest` (`board_id` from `profiles_get_pinterest_boards`, `link`), `linkedin` (`link`, `link_title`), `facebook` (`link`), `threads` / `telegram` (`link`, text-only).
- Google Business Profile: events (`eventEnabled`, `startDateTimeAt`, `endDateTimeAt`), CTA (`callToActionEnabled`, `callToActionType`, `callToActionUrl`), or offers (`offerEnabled`, `offer` with `couponCode` / `redeemOnlineUrl` / `termsConditions`; requires `title` and start/end dates, cannot combine with CTA).
- Top-level `post_options`: `media_spoiler` (Threads, Telegram), `silent` (Telegram), `link_preview` (Telegram, Odnoklassniki), `link_preview_size` (`auto` | `small` | `large`, Telegram), `link_preview_above_text` (Telegram), `show_caption_above_media` (Telegram, including albums), `disable_reshare` (LinkedIn, Telegram bot), `topic_tag` (Threads), `reply_settings` (`everyone` | `following` | `mentioned` | `subscribers` | `verified`, X), `primary_attachments_mode` (`carousel` | `grid`, VK).
- `first_comment` posts a follow-up comment on Instagram, Facebook and LinkedIn. On other platforms the API accepts it and drops it — say it will not be posted.
- `delete_at_enable` with `delete_at_offset_value` and `delete_at_offset_unit` (60, 3600, 86400 or 604800 seconds) removes the post after it publishes. Every platform.
- `title` is required for YouTube and recommended for Pinterest.

## Editing and deleting

- `posts_update` changes a draft or scheduled post only. A published post cannot be edited. Say that plainly instead of retrying.
- `media_ids` in `posts_update` replaces existing media. `media_urls` is merged.
- `posts_delete` removes drafts and scheduled posts. Confirm with the user first, because it cannot be undone.

## Errors

A 422 carries `code`, `message` and `retryable`. If `retryable` is `false` (for example `publish_date_after_plan`), do not send the same request again. Explain the problem and offer a fix, such as an earlier date.
