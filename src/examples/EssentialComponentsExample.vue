<template>
  <div class="px-5 h-100 ovf-y-a py-4 fc fg-24px">
    <!-- TAlert -->
    <div>
      <h3 class="mb-2">Alert (TAlert)</h3>
      <div class="fc fg-10px">
        <t-alert type="info" title="Thông báo hệ thống" description="Bản cập nhật v1.1 đã sẵn sàng để nâng cấp." closable />
        <t-alert type="success" title="Thành công" description="Dữ liệu của bạn đã được lưu tự động." />
        <t-alert type="warning" title="Cảnh báo" description="Bộ nhớ lưu trữ sắp đầy (đã dùng 89%)." closable />
        <t-alert type="danger" title="Lỗi hệ thống" description="Không thể kết nối đến máy chủ xác thực." />
      </div>
    </div>

    <t-divider dashed>Thành phần phân cách & nhãn</t-divider>

    <!-- TTag -->
    <div>
      <h3 class="mb-2">Tag / Chip (TTag)</h3>
      <div class="fr ai-c fw-w fg-8px mb-2">
        <t-tag>Mặc định</t-tag>
        <t-tag type="primary">Primary</t-tag>
        <t-tag type="success">Success</t-tag>
        <t-tag type="warning">Warning</t-tag>
        <t-tag type="danger">Danger</t-tag>
        <t-tag type="info">Info</t-tag>
      </div>
      <div class="fr ai-c fw-w fg-8px">
        <t-tag size="small" type="primary">Small</t-tag>
        <t-tag size="medium" type="primary">Medium</t-tag>
        <t-tag size="large" type="primary">Large</t-tag>
        <t-tag round type="success">Bo tròn (Round)</t-tag>
        <t-tag closable type="danger" @close="onCloseTag">Có thể đóng</t-tag>
      </div>
    </div>

    <!-- TBadge -->
    <div>
      <h3 class="mb-2">Badge (TBadge)</h3>
      <div class="fr ai-c fw-w fg-24px">
        <t-badge :value="5">
          <t-btn>Tin nhắn</t-btn>
        </t-badge>
        <t-badge :value="120" :max="99">
          <t-btn primary>Thông báo</t-btn>
        </t-badge>
        <t-badge dot type="danger">
          <t-btn secondary>Cập nhật mới</t-btn>
        </t-badge>
        <t-badge :value="'HOT'" type="warning">
          <t-btn tertiary>Khuyến mãi</t-btn>
        </t-badge>
        <!-- Standalone -->
        <t-badge :value="8" type="success" />
        <t-badge :value="99" type="info" />
      </div>
    </div>

    <t-divider content-position="left">Avatar</t-divider>

    <!-- TAvatar -->
    <div>
      <h3 class="mb-2">Avatar (TAvatar)</h3>
      <div class="fr ai-c fw-w fg-16px mb-2">
        <t-avatar size="small" text="VU" />
        <t-avatar size="medium" text="TV" background-color="#165dff" />
        <t-avatar size="large" text="AG" background-color="#00b42a" />
        <t-avatar :size="56" text="UX" background-color="#ff7d00" shape="square" />
        <t-avatar src="https://picsum.photos/100/100" size="large" />
        <t-avatar size="medium" />
      </div>
    </div>

    <!-- TDivider -->
    <div>
      <h3 class="mb-2">Divider (TDivider)</h3>
      <t-divider />
      <div class="fr ai-c">
        <span>Trang chủ</span>
        <t-divider direction="vertical" />
        <span>Sản phẩm</span>
        <t-divider direction="vertical" />
        <span>Giới thiệu</span>
      </div>
      <t-divider content-position="left">Căn trái</t-divider>
      <t-divider content-position="center">Căn giữa</t-divider>
      <t-divider content-position="right">Căn phải</t-divider>
    </div>
  </div>
</template>

<script setup>
import {
  TAlert,
  TBadge,
  TTag,
  TAvatar,
  TDivider,
  TBtn
} from '../components'

const onCloseTag = () => {
  alert('Đã nhấn đóng tag!')
}
</script>
