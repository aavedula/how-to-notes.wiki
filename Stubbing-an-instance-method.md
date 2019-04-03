[[Back | Ruby on Rails - Info and Snippets of code]]  

          allow(Insight::DownloadCSVController).
            to receive(:new).and_return(controller)
          allow(controller).
            to receive(:insight_csv_params).and_call_original
          allow(controller).to receive(:params).and_return(params)