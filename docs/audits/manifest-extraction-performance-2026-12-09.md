# Manifest extraction performance

PackWrite now uses the runtime's Unicode character count and direct character access while extracting a manifest. A trimmed closing fence can be removed directly. The fallback skips a second scan when the text and the unfenced candidate are identical.

Four alternating samples parsed the same 13,000-character synthetic manifest twice, first in a fenced response and then inside surrounding prose. On Kujo 1.10.0 and Intel macOS, the median fell from 374.77 ms at baseline 042f2c83e557bda47c9de52b6860bcba3f5298e6 to 80.67 ms, a 78.5% reduction. The normalized manifest was identical in all eight samples. The workload includes multibyte characters, escaped quotation marks and braces inside content.

Both the minimum Kujo 1.4.0 and current Kujo 1.10.0 passed 257 unit checks and 119 offline CLI integration checks. New fixtures cover Unicode prose and fence handling.
