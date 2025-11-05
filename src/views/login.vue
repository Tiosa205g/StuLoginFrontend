<script>
import {defineComponent, reactive, ref} from "vue";
import { message } from 'ant-design-vue';
import { UserOutlined, LockOutlined } from '@ant-design/icons-vue';
import axios  from "axios";
import router from "@/router/index.js";
export default defineComponent({
  components: {
    UserOutlined,
    LockOutlined
  },
  setup() {
    const formRef = ref();
    const loginForm = reactive({
      username: "",
      password: "",
      remember: false
    })
    function OnSubmit() {
      // 注意后端地址和端口号要根据实际情况修改
      axios.post("http://10.67.44.2:8080/api/login",{
        username: loginForm.username,
        password: loginForm.password
      },{withCredentials:true}).then(res => {
        console.log(res.data.code);
        if (res.data.code === 200) {
          message.success("登录成功");
          // 可以在这里处理登录成功后的逻辑，比如跳转到主页
          console.log("登录成功", res.data);
          router.push('/service'); // 跳转到服务页面
        } else {
          message.error(res.data.message || "登录失败，请检查用户名和密码");
        }
      }).catch(err => {
        console.log(err);
        message.error("登录请求失败，请稍后再试");
      })
    }
    return { formRef, loginForm, message, OnSubmit};

  }
});
</script>

<template>
  <div id="app-container">
    <div class="content">
      <a-card>
        <p>STUer管理系统</p>
        <a-form name="loginForm" :model="loginForm" ref="formRef" @Finish="OnSubmit">
          <a-form-item label="学号" name="username">
            <a-input v-model:value="loginForm.username" placeholder="请输入学号" autocomplete="username">
              <template #prefix>
                <user-outlined type="user" />
              </template>
            </a-input>
          </a-form-item>
          <a-form-item label="密码" name="password">
            <a-input-password v-model:value="loginForm.password" placeholder="请输入密码" autocomplete="password">
              <template #prefix>
                <lock-outlined type="lock" />
              </template>
            </a-input-password>
          </a-form-item>
          <a-form-item name="remember">
            <a-checkbox v-model:checked="loginForm.remember">记住密码</a-checkbox>
          </a-form-item>
          <a-form-item>
            <a-button type="primary" html-type="submit" size="large" block>登录</a-button>
          </a-form-item>

        </a-form>

      </a-card>
    </div>
  </div>
</template>

<style>
#app {
  width: 100vw;
  height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;

}
#app a-layout,a-layout-content {
  width: 100%;
  height: 100%;
}
.ant-checkbox-wrapper {
  width: 100%;
  justify-content: flex-start;
  display: flex;
}
.ant-form-item {
  margin-bottom: 12px;
}
.content p{
  color: #181819;
  font-size: 24px;
  margin-bottom: 20px;
}
.content {
  width: 100%;
  height: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-family: Avenir, Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  text-align: center;
  justify-items: center;
  border-radius: 20px;
  padding: 20px;
  flex-direction: column;
  background-color: #5f94bf;
}
body, html {
  height: 100%;
  margin: 0;
  padding: 0;
}
body {
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  background-color: #5f94bf;
}
</style>