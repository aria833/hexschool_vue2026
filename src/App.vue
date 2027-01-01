<script setup>
import AppHeader from "./components/AppHeader.vue";
import AppFooter from "./components/AppFooter.vue";

import axios from "axios";
import { ref, computed, onMounted, useTemplateRef } from "vue";

import { Modal, Toast } from "bootstrap";

const API_BASE = import.meta.env.VITE_API_BASE;
const API_PATH = import.meta.env.VITE_API_PATH;

// 判斷是否登入
const isAuth = ref(false);

// 帳號密碼
const formData = ref({
  username: "",
  password: "",
});

const defaultProduct = {
  title: "",
  category: "",
  origin_price: 0,
  price: 0,
  unit: "",
  description: "",
  content: "",
  is_enabled: 0,
  imageUrl: "",
  imagesUrl: [],
};
const products = ref([]);
const tempProduct = ref({ ...defaultProduct });
const modalType = ref("");
const modalTitle = computed(() => {
  if (modalType.value === "edit") return "編輯";
  if (modalType.value === "delete") return "刪除";
  return "新增";
});

const productModalRef = useTemplateRef("productModalRef");
let productModal = null;
const isSubmitting = ref(false);

const toastRef = useTemplateRef("toastRef");
let toastInstance = null;
const toastMessage = ref("");
const toastType = ref("success"); // "success" | "danger" | "warning"

const showToast = (message, type = "success") => {
  toastMessage.value = message || "操作完成";
  toastType.value = type;
  toastInstance?.show();
};

// 把主圖跟附圖合併在一起
const allImages = computed(() => {
  if (!tempProduct.value) return [];
  const list = [];
  if (tempProduct.value.imageUrl) list.push(tempProduct.value.imageUrl);
  if (Array.isArray(tempProduct.value.imagesUrl)) {
    tempProduct.value.imagesUrl.forEach((url) => {
      if (url && !list.includes(url)) list.push(url);
    });
  }
  return list;
});

// 打登入API
// API: /v2/admin/signin
const handleSubmit = async () => {
  try {
    const response = await axios.post(
      `${API_BASE}/admin/signin`,
      formData.value,
    );

    const { token, expired } = response.data;

    document.cookie = `hexToken=${token}; path=/; expires=${new Date(expired).toUTCString()};`;
    axios.defaults.headers.common.Authorization = token;

    await getProducts();
    isAuth.value = true;
  } catch (error) {
    showToast(error.response?.data?.message || "登入失敗", "danger");
  }
};

// 取得產品列表
// API: /v2/api/{api_path}/admin/products
const getProducts = async () => {
  try {
    const response = await axios.get(
      `${API_BASE}/api/${API_PATH}/admin/products`,
    );
    products.value = response.data.products;
  } catch (error) {
    showToast(error.response?.data?.message || "取得產品列表失敗", "danger");
  }
};

const updateProduct = async () => {
  isSubmitting.value = true;
  try {
    const product = {
      ...tempProduct.value,
      imagesUrl: tempProduct.value.imagesUrl.filter((url) => url !== ""),
    };
    let apiMethod = "post";
    let url = `${API_BASE}/api/${API_PATH}/admin/product`;

    if (modalType.value === "edit") {
      apiMethod = "put";
      url = `${API_BASE}/api/${API_PATH}/admin/product/${tempProduct.value.id}`;
    }

    const response = await axios[apiMethod](url, { data: product });
    showToast(response.data.message || "儲存成功", "success");

    productModal.hide();
    await getProducts();
  } catch (error) {
    howToast(error.response?.data?.message || "儲存失敗", "danger");
  } finally {
    isSubmitting.value = false;
  }
};

const deleteProduct = async () => {
  isSubmitting.value = true;
  try {
    const response = await axios.delete(
      `${API_BASE}/api/${API_PATH}/admin/product/${tempProduct.value.id}`,
    );
    showToast(response.data.message || "刪除成功", "success");

    productModal.hide();
    await getProducts();
  } catch (error) {
    showToast(error.response?.data?.message || "刪除失敗", "danger");
  } finally {
    isSubmitting.value = false;
  }
};

// 確認是否已經登入
// API: /v2/api/user/check
const checkAdmin = async () => {
  try {
    // 從 cookie 中取得token
    const token = document.cookie
      .split("; ")
      .find((row) => row.startsWith("hexToken="))
      ?.split("=")[1];

    if (!token) return;
    axios.defaults.headers.common.Authorization = token;

    await axios.post(`${API_BASE}/api/user/check`);
    await getProducts();
    isAuth.value = true;
  } catch (error) {
    document.cookie = `hexToken=; path=/; expires=Thu, 01 Jan 1970 00:00:00 GMT;`;
    delete axios.defaults.headers.common.Authorization;
    showToast(
      error.response?.data?.message || "驗證已過期，請重新登入",
      "warning",
    );
  }
};

const openModal = (type, item = {}) => {
  modalType.value = type;
  tempProduct.value = {
    ...defaultProduct,
    ...item,
    imagesUrl: [...(item.imagesUrl ?? [])],
  };
  productModal.show();
};

// 渲染完成後呼叫 checkLogin()
onMounted(() => {
  productModal = new Modal(productModalRef.value, {
    keyboard: false,
  });
  toastInstance = new Toast(toastRef.value, {
    delay: 1000,
  });
  checkAdmin();
});
</script>

<template>
  <div class="d-flex flex-column min-vh-100">
    <AppHeader title="產品管理後台" />
    <!--尚未登入時的介面-->
    <div v-if="!isAuth" class="container login">
      <div class="row justify-content-center">
        <h1 class="h3 mb-3 font-weight-normal">請先登入</h1>
        <div class="col-8">
          <form id="form" class="form-signin" @submit.prevent="handleSubmit">
            <div class="form-floating mb-3">
              <input
                type="email"
                class="form-control"
                id="username"
                placeholder="name@example.com"
                v-model="formData.username"
                required
                autofocus
              />
              <label for="username">Email address</label>
            </div>
            <div class="form-floating">
              <input
                type="password"
                class="form-control"
                id="password"
                placeholder="Password"
                v-model="formData.password"
                required
              />
              <label for="password">Password</label>
            </div>
            <button class="btn btn-lg btn-primary w-100 mt-3" type="submit">
              登入
            </button>
          </form>
        </div>
      </div>
      <p class="mt-5 mb-3 text-muted">&copy; 2026~∞ - 六角學院</p>
    </div>

    <!--已登入時的介面-->
    <div v-else>
      <div class="container">
        <h2>產品列表</h2>
        <div class="text-end">
          <button
            type="button"
            class="btn btn-primary"
            @click="openModal('new')"
          >
            新增產品
          </button>
        </div>
        <table class="table table-hover mt-4">
          <thead>
            <tr>
              <th width="120">類別</th>
              <th width="150">產品名稱</th>
              <th width="120">原價</th>
              <th width="120">售價</th>
              <th width="150">是否啟用</th>
              <th width="120">編輯</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="product in products" :key="product.id">
              <td width="150">{{ product.category }}</td>
              <th scope="row">{{ product.title }}</th>
              <td width="120">
                {{ product.origin_price }}
              </td>
              <td width="120" class="text-danger">
                {{ product.price }}
              </td>
              <td width="150">
                <span class="text-success" v-if="product.is_enabled">啟用</span>
                <span v-else class="text-danger">未啟用</span>
              </td>
              <td width="120">
                <div class="btn-group">
                  <button
                    type="button"
                    class="btn btn-outline-primary btn-sm"
                    @click="openModal('edit', product)"
                  >
                    編輯
                  </button>
                  <button
                    type="button"
                    class="btn btn-outline-danger btn-sm"
                    @click="openModal('delete', product)"
                  >
                    刪除
                  </button>
                </div>
              </td>
            </tr>
          </tbody>
        </table>
        <p class="mt-5">
          目前有 <span>{{ products.length }}</span> 項產品
        </p>
      </div>
    </div>

    <!-- Modal -->
    <div
      id="productModal"
      ref="productModalRef"
      class="modal fade"
      tabindex="-1"
      aria-labelledby="productModalLabel"
      aria-hidden="true"
    >
      <div class="modal-dialog modal-xl">
        <div class="modal-content border-0">
          <!-- 刪除時標題列為紅色，其餘為黑色：動態 class -->
          <div
            class="modal-header text-white"
            :class="modalType === 'delete' ? 'bg-danger' : 'bg-dark'"
          >
            <h5 id="productModalLabel" class="modal-title">
              <span>{{ modalTitle }}</span>
            </h5>
            <!-- data-bs-dismiss="modal"：Bootstrap 內建的關閉功能 -->
            <button
              type="button"
              class="btn-close"
              data-bs-dismiss="modal"
              aria-label="Close"
            ></button>
          </div>

          <div class="modal-body">
            <p v-if="modalType === 'delete'" class="fs-4">
              確認要刪除
              <span class="text-danger">{{ tempProduct.title }}</span> 嗎？
            </p>
            <div v-else class="row">
              <div class="col-sm-4">
                <div class="mb-2">
                  <div class="mb-3">
                    <label for="imageUrl" class="form-label"
                      >輸入圖片網址</label
                    >
                    <input
                      id="imageUrl"
                      type="text"
                      class="form-control"
                      placeholder="請輸入圖片連結"
                      v-model="tempProduct.imageUrl"
                    />
                  </div>
                  <img class="img-fluid" :src="tempProduct.imageUrl" alt="" />
                </div>

                <!-- 步驟 7：副圖 -->
                <div
                  class="mb-2"
                  v-for="(url, index) in tempProduct.imagesUrl"
                  :key="index"
                >
                  <div class="mb-3">
                    <label class="form-label" :for="`images${index}`">
                      副圖網址{{ index + 1 }}
                    </label>
                    <input
                      :id="`images${index}`"
                      type="text"
                      class="form-control"
                      placeholder="請輸入圖片連結"
                      v-model="tempProduct.imagesUrl[index]"
                    />
                  </div>
                  <img class="img-fluid" :src="url" alt="" />
                </div>
                <div
                  v-if="
                    tempProduct.imagesUrl === 0 ||
                    tempProduct.imagesUrl[tempProduct.imagesUrl.length - 1]
                  "
                >
                  <button
                    class="btn btn-outline-primary btn-sm d-block w-100"
                    @click="tempProduct.imagesUrl.push('')"
                  >
                    新增圖片
                  </button>
                </div>
                <div v-if="tempProduct.imagesUrl.length > 0">
                  <button
                    class="btn btn-outline-danger btn-sm d-block w-100"
                    @click="tempProduct.imagesUrl.pop()"
                  >
                    刪除圖片
                  </button>
                </div>
              </div>
              <div class="col-sm-8">
                <div class="mb-3">
                  <label for="title" class="form-label">標題</label>
                  <input
                    id="title"
                    type="text"
                    class="form-control"
                    placeholder="請輸入標題"
                    v-model="tempProduct.title"
                  />
                </div>

                <div class="row">
                  <div class="mb-3 col-md-6">
                    <label for="category" class="form-label">分類</label>
                    <input
                      id="category"
                      type="text"
                      class="form-control"
                      placeholder="請輸入分類"
                      v-model="tempProduct.category"
                    />
                  </div>
                  <div class="mb-3 col-md-6">
                    <label for="unit" class="form-label">單位</label>
                    <input
                      id="unit"
                      type="text"
                      class="form-control"
                      placeholder="請輸入單位"
                      v-model="tempProduct.unit"
                    />
                  </div>
                </div>

                <div class="row">
                  <div class="mb-3 col-md-6">
                    <label for="origin_price" class="form-label">原價</label>
                    <input
                      id="origin_price"
                      type="number"
                      min="0"
                      class="form-control"
                      placeholder="請輸入原價"
                      v-model="tempProduct.origin_price"
                    />
                  </div>
                  <div class="mb-3 col-md-6">
                    <label for="price" class="form-label">售價</label>
                    <input
                      id="price"
                      type="number"
                      min="0"
                      class="form-control"
                      placeholder="請輸入售價"
                      v-model="tempProduct.price"
                    />
                  </div>
                </div>
                <hr />

                <div class="mb-3">
                  <label for="description" class="form-label">產品描述</label>
                  <textarea
                    id="description"
                    class="form-control"
                    placeholder="請輸入產品描述"
                    v-model="tempProduct.description"
                  ></textarea>
                </div>
                <div class="mb-3">
                  <label for="content" class="form-label">說明內容</label>
                  <textarea
                    id="content"
                    class="form-control"
                    placeholder="請輸入說明內容"
                    v-model="tempProduct.content"
                  ></textarea>
                </div>
                <div class="mb-3">
                  <div class="form-check">
                    <input
                      id="is_enabled"
                      class="form-check-input"
                      type="checkbox"
                      v-model="tempProduct.is_enabled"
                      :true-value="1"
                      :false-value="1"
                    />
                    <label class="form-check-label" for="is_enabled"
                      >是否啟用</label
                    >
                  </div>
                </div>
              </div>
            </div>
          </div>

          <div class="modal-footer">
            <button
              type="button"
              class="btn btn-outline-secondary"
              data-bs-dismiss="modal"
            >
              取消
            </button>
            <button
              type="button"
              class="btn btn-danger"
              data-bs-dismiss="modal"
              v-if="modalType === 'delete'"
              :disabled="isSubmitting"
              @click="deleteProduct"
            >
              刪除
            </button>
            <button
              type="button"
              class="btn btn-primary"
              data-bs-dismiss="modal"
              v-else
              :disabled="isSubmitting"
              @click="updateProduct"
            >
              儲存
            </button>
          </div>
        </div>
      </div>
    </div>

    <!-- Toast -->
    <div
      class="toast-container position-fixed bottom-0 end-0 p-3"
      style="z-index: 1090"
    >
      <div
        ref="toastRef"
        class="toast align-items-center border-0"
        :class="`text-bg-${toastType}`"
        role="alert"
        aria-live="assertive"
        aria-atomic="true"
      >
        <div class="d-flex">
          <div class="toast-body">{{ toastMessage }}</div>
          <button
            type="button"
            class="btn-close btn-close-white me-2 m-auto"
            data-bs-dismiss="toast"
            aria-label="Close"
          ></button>
        </div>
      </div>
    </div>

    <AppFooter brand="Product" :year="2026" class="mt-auto" />
  </div>
</template>
